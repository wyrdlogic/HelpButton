# Data Model: Emergency Support Trigger MVP

**Phase 1 Output** | **Date**: 2025-12-15

## Entity Relationship Diagram

```
┌──────────────┐         ┌─────────────────────┐
│ UserProfile  │ 1     * │  EmergencyContact   │
│              ├─────────┤                     │
│ - userName   │  owns   │ - id                │
│ - phoneNumber│         │ - name              │
└──────────────┘         │ - phoneNumber       │
                         │ - consentStatus     │
                         │ - consentTimestamp  │
                         │ - contactMethods    │
                         └─────────────────────┘
                                  │
                                  │ referenced in
                                  │
                                  ▼
                         ┌─────────────────────┐
                         │  EmergencyRequest   │
                         │                     │
                         │ - id                │
                         │ - timestamp         │
                         │ - smsQueue          │
                         │ - status            │
                         └─────────────────────┘
```

## Entity Definitions

### 1. UserProfile

**Purpose**: Represents the app user (person who triggers emergencies)

**Attributes**:

- `userName` (String): Display name for SMS personalization (e.g., "Alice")
- `phoneNumber` (String): User's phone number, serves as serverless identity

**Validation Rules**:

- `userName`: Non-empty, 1-50 characters, UTF-8 (FR-000)
- `phoneNumber`: E.164 format recommended (e.g., +12345678901), non-empty

**State Transitions**: None (immutable after first-run setup)

**Storage**: Secure storage, key: `user_profile`

**Freezed Model**:

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user_profile.freezed.dart';
part 'user_profile.g.dart';

@freezed
class UserProfile with _$UserProfile {
  const factory UserProfile({
    required String userName,
    required String phoneNumber,
  }) = _UserProfile;

  factory UserProfile.fromJson(Map<String, dynamic> json) =>
      _$UserProfileFromJson(json);
}
```

---

### 2. EmergencyContact

**Purpose**: Represents a trusted person who receives emergency notifications

**Attributes**:

- `id` (String): UUID v4, unique identifier
- `name` (String): Contact's display name (e.g., "Bob Jones")
- `phoneNumber` (String): Contact's phone number for SMS
- `consentStatus` (ConsentStatus enum): Current consent state
- `consentTimestamp` (DateTime): When consent was granted/revoked
- `contactMethods` (List<ContactMethod> enum): Preferred communication methods (call, SMS, video)

**Validation Rules**:

- `name`: Non-empty, 1-100 characters, UTF-8 (FR-001)
- `phoneNumber`: E.164 format recommended, non-empty (FR-001)
- `contactMethods`: At least one method selected (FR-004)

**State Transitions**:

```
[Pending Invite] → SMS sent → [Awaiting Reply]
                         ↓
                    Reply "ACCEPT"
                         ↓
                   [Active] ← Consent granted (FR-003, FR-027)
                      ↓
                 User revokes
                      ↓
                   [Revoked] (FR-028)
```

**Storage**: Secure storage, key: `emergency_contacts` (JSON array)

**Freezed Model**:

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'emergency_contact.freezed.dart';
part 'emergency_contact.g.dart';

enum ConsentStatus {
  @JsonValue('pending')
  pendingInvite,
  
  @JsonValue('awaiting')
  awaitingReply,
  
  @JsonValue('active')
  active,
  
  @JsonValue('revoked')
  revoked,
}

enum ContactMethod {
  @JsonValue('call')
  call,
  
  @JsonValue('sms')
  sms,
  
  @JsonValue('video')
  video,
}

@freezed
class EmergencyContact with _$EmergencyContact {
  const factory EmergencyContact({
    required String id,
    required String name,
    required String phoneNumber,
    required ConsentStatus consentStatus,
    required DateTime consentTimestamp,
    required List<ContactMethod> contactMethods,
  }) = _EmergencyContact;

  factory EmergencyContact.fromJson(Map<String, dynamic> json) =>
      _$EmergencyContactFromJson(json);
}
```

---

### 3. EmergencyRequest

**Purpose**: Represents a single emergency trigger event with SMS delivery tracking

**Attributes**:

- `id` (String): UUID v4, unique identifier for this trigger event
- `timestamp` (DateTime): When the button was pressed (FR-007)
- `smsQueue` (List<PendingSms>): SMS messages pending/sent for this trigger
- `status` (RequestStatus enum): Overall status of this emergency trigger

**Validation Rules**:

- `timestamp`: Must be ≤ current time
- `smsQueue`: At least one entry (one per active contact)

**State Transitions**:

```
[Queued] → Network available → [Sending] → All sent → [Delivered]
                                   ↓
                              Some failed → [PartialFailure]
                                   ↓
                           Retry successful → [Delivered]
```

**Storage**: Temporary in-memory during active emergency, persisted to secure storage for recovery (key: `active_emergency_request`)

**Freezed Model**:

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'emergency_request.freezed.dart';
part 'emergency_request.g.dart';

enum RequestStatus {
  @JsonValue('queued')
  queued,
  
  @JsonValue('sending')
  sending,
  
  @JsonValue('delivered')
  delivered,
  
  @JsonValue('partialFailure')
  partialFailure,
}

enum SmsStatus {
  @JsonValue('pending')
  pending,
  
  @JsonValue('sent')
  sent,
  
  @JsonValue('failed')
  failed,
}

@freezed
class PendingSms with _$PendingSms {
  const factory PendingSms({
    required String contactId,
    required String phoneNumber,
    required String message,
    required SmsStatus status,
    String? errorMessage,
  }) = _PendingSms;

  factory PendingSms.fromJson(Map<String, dynamic> json) =>
      _$PendingSmsFromJson(json);
}

@freezed
class EmergencyRequest with _$EmergencyRequest {
  const factory EmergencyRequest({
    required String id,
    required DateTime timestamp,
    required List<PendingSms> smsQueue,
    required RequestStatus status,
  }) = _EmergencyRequest;

  factory EmergencyRequest.fromJson(Map<String, dynamic> json) =>
      _$EmergencyRequestFromJson(json);
}
```

---

## Derived Data

### SMS Message Templates

**Invitation SMS** (FR-002):

```
Hi [ContactName],

[UserName] has added you as an emergency contact in their HelpButton app. If you accept, you'll be notified when they reach out for support.

Reply "ACCEPT" to confirm.
```

**Emergency Notification SMS** (FR-007):

```
[UserName] needs support right now.
Sent at [Timestamp in local time]

Preferred contact: [Call/SMS/Video per FR-004]
```

**Example**:

```
Alice needs support right now.
Sent at 3:45 PM

Preferred contact: Call, SMS
```

---

## Data Access Patterns

### Setup Flow (First Run)

1. **Create UserProfile**: Collect `userName`, `phoneNumber` → Store in secure storage
2. **Add EmergencyContact**:
   - Generate UUID for `id`
   - Set `consentStatus = pendingInvite`
   - Set `consentTimestamp = now()`
   - Store to `emergency_contacts` array
3. **Send Invitation SMS**: Generate message → Queue for sending

### Trigger Flow

1. **Load Active Contacts**: Query `emergency_contacts` where `consentStatus == active`
2. **Create EmergencyRequest**:
   - Generate UUID for `id`
   - Set `timestamp = now()`
   - Create `PendingSms` for each active contact
   - Set `status = queued`
3. **Send SMS**: Iterate `smsQueue`, update `SmsStatus` per result
4. **Update Request Status**: Set to `delivered` or `partialFailure` based on outcomes

### Consent Management

1. **Grant Consent** (FR-027):
   - Update `EmergencyContact.consentStatus = active`
   - Update `consentTimestamp = now()`
   - Log action (no PII in logs, just timestamp and success)
2. **Revoke Consent** (FR-028):
   - Update `EmergencyContact.consentStatus = revoked`
   - Update `consentTimestamp = now()`
   - Remove from active contact list

---

## Performance Considerations

### Contact List Size

- **MVP**: 5-10 contacts (reasonable for mental health support circle)
- **Storage**: ~1-2 KB JSON per contact (negligible for secure storage)
- **Trigger Time**: <3s to generate and send all SMS (FR-007 performance target)

### Data Serialization

- **Freezed**: Generated code, compile-time optimization
- **JSON**: UTF-8 encoding, minimal overhead
- **Secure Storage**: Platform-native encryption (AES-256), minimal latency (<50ms read/write)

---

## Privacy & Security

### Encryption at Rest (FR-029)

- **Storage**: flutter_secure_storage (iOS Keychain, Android EncryptedSharedPreferences)
- **Keys**: System-managed encryption keys (not accessible to app)
- **Data**: All entities serialized to JSON, encrypted before disk write

### No Sensitive Data in Logs

- **UserProfile**: NEVER log `userName` or `phoneNumber`
- **EmergencyContact**: Log `id` only, never name/phone
- **EmergencyRequest**: Log status transitions, never message content
- **Errors**: Sanitize stack traces to remove phone numbers

---

## Testing Data

### Mock Fixtures

**UserProfile**:

```dart
final mockUserProfile = UserProfile(
  userName: 'Test User',
  phoneNumber: '+12345678901',
);
```

**EmergencyContact (Active)**:

```dart
final mockActiveContact = EmergencyContact(
  id: '123e4567-e89b-12d3-a456-426614174000',
  name: 'Mock Contact',
  phoneNumber: '+19876543210',
  consentStatus: ConsentStatus.active,
  consentTimestamp: DateTime(2025, 12, 15, 10, 30),
  contactMethods: [ContactMethod.call, ContactMethod.sms],
);
```

**EmergencyRequest**:

```dart
final mockEmergencyRequest = EmergencyRequest(
  id: 'req-123',
  timestamp: DateTime(2025, 12, 15, 15, 45),
  smsQueue: [
    PendingSms(
      contactId: mockActiveContact.id,
      phoneNumber: mockActiveContact.phoneNumber,
      message: 'Test User needs support right now.\nSent at 3:45 PM',
      status: SmsStatus.pending,
    ),
  ],
  status: RequestStatus.queued,
);
```
