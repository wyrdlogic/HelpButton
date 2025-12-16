# Research: Emergency Support Trigger MVP

**Phase 0 Output** | **Date**: 2025-12-15

## Research Questions Resolved

### 1. Flutter SMS Sending (Serverless Requirement)

**Decision**: Platform-specific SMS APIs via different approaches per platform

**Rationale**:

- **Android**: `telephony` package (^0.2.0) wraps native SmsManager API. Mature, direct access to device SMS.
- **iOS**: Platform channels to `MFMessageComposeViewController`. iOS doesn't allow background SMS sending, but presents native message compose UI with pre-filled content. User must tap "Send" (acceptable for emergency context - ensures user intent).

**Alternatives Considered**:

- `flutter_sms` package: Less maintained, mixed reviews for iOS support
- Third-party SMS gateway (Twilio): Violates serverless requirement, adds cost/complexity
- Share intent: Too many steps, poor UX for emergency

**Implementation Pattern**:

```dart
// Abstract interface
abstract class ISmsRepository {
  Future<SmsResult> sendSms(String phoneNumber, String message);
}

// Android implementation using telephony
class AndroidSmsRepository implements ISmsRepository {
  final Telephony telephony;
  // Direct SMS send via SmsManager
}

// iOS implementation using platform channels
class IosSmsRepository implements ISmsRepository {
  final MethodChannel channel;
  // Presents MFMessageComposeViewController
}
```

### 2. Encrypted Local Storage (Privacy First)

**Decision**: `flutter_secure_storage` ^9.0.0

**Rationale**:

- **iOS**: Wraps Keychain Services (AES-256 encryption, secure enclave integration)
- **Android**: Wraps EncryptedSharedPreferences (AES-256-GCM encryption)
- Battle-tested package, 3k+ GitHub stars, active maintenance
- Simple key-value API suitable for contact list JSON storage

**Alternatives Considered**:

- `hive` + `hive_flutter`: Requires manual encryption layer, more complex for simple needs
- `sqflite` + `sqlcipher_flutter_libs`: Overkill for MVP (small dataset), added complexity
- Plain SharedPreferences: NOT encrypted, violates constitution

**Data Structure**:

```dart
// Stored as JSON string
{
  "userName": "Alice Smith",
  "contacts": [
    {
      "id": "uuid-v4",
      "name": "Bob Jones",
      "phoneNumber": "+1234567890",
      "consentStatus": "accepted",
      "consentTimestamp": "2025-12-15T10:30:00Z"
    }
  ]
}
```

### 3. State Management Architecture (Riverpod)

**Decision**: Riverpod 2.4+ with `StateNotifier` for ViewModels

**Rationale**:

- **Compile-safe**: Provider errors caught at compile-time, not runtime (critical for emergency app)
- **Testable**: Easy to mock providers, isolated unit tests
- **Scoped state**: Family providers for per-contact state
- **DI built-in**: Natural dependency injection without service locators

**Pattern**:

```dart
// ViewModel as StateNotifier
class SetupViewModel extends StateNotifier<SetupState> {
  final IContactRepository _contactRepo;
  
  SetupViewModel(this._contactRepo) : super(SetupState.initial());
  
  Future<void> addContact(String name, String phone) async {
    // Business logic here
  }
}

// Provider definition
final setupViewModelProvider = StateNotifierProvider<SetupViewModel, SetupState>(
  (ref) => SetupViewModel(ref.watch(contactRepositoryProvider)),
);
```

**Alternatives Considered**:

- `Provider`: Less type-safe, deprecated in favor of Riverpod
- `BLoC`: More boilerplate, overkill for MVP simplicity
- `GetX`: Service locator pattern violates DI best practices

### 4. Immutable Models (Freezed)

**Decision**: Freezed 2.4+ with json_serializable

**Rationale**:

- **Immutability**: Prevents accidental state mutations (critical for contact data integrity)
- **Equality**: Value equality out of the box for testing
- **Serialization**: Code generation for JSON encoding/decoding
- **Union types**: Useful for result types (Success/Failure)

**Pattern**:

```dart
@freezed
class EmergencyContact with _$EmergencyContact {
  const factory EmergencyContact({
    required String id,
    required String name,
    required String phoneNumber,
    required ConsentStatus consentStatus,
    required DateTime consentTimestamp,
  }) = _EmergencyContact;
  
  factory EmergencyContact.fromJson(Map<String, dynamic> json) =>
      _$EmergencyContactFromJson(json);
}
```

### 5. SMS Permission Handling (Mobile-First)

**Decision**: `permission_handler` ^11.0.0 with explicit permission flow

**Rationale**:

- **Android**: Request `SEND_SMS` permission at first contact addition (just-in-time)
- **iOS**: No SMS permission needed (MFMessageComposeViewController handles consent)
- Clear error messaging if permission denied (ER-002: supportive, actionable)

**Flow**:

```dart
// SetupViewModel
Future<void> addContact(String name, String phone) async {
  if (Platform.isAndroid) {
    final status = await Permission.sms.request();
    if (!status.isGranted) {
      state = state.copyWith(
        error: 'SMS permission needed to send emergency notifications. '
               'You can enable it in Settings > Apps > HelpButton > Permissions.'
      );
      return;
    }
  }
  // Proceed with add contact
}
```

### 6. Offline Queueing (Error Resilience)

**Decision**: In-memory queue with persistent flag in storage

**Rationale**:

- **MVP simplicity**: Single trigger per session (no concurrent emergencies)
- **Queue structure**: List of pending SMS in `EmergencyRequest` model
- **Retry logic**: Check network connectivity, retry failed sends, mark delivered
- **Persistence**: Queue survives app restart via secure storage

**Pattern**:

```dart
class EmergencyRequest {
  final String id;
  final DateTime timestamp;
  final List<PendingSms> queue; // [contact, message, status]
  
  // Persist to storage, resume on app launch
}
```

### 7. Accessibility (WCAG 2.2 AA)

**Decision**: Built-in Flutter Semantics + manual testing

**Rationale**:

- **Flutter framework**: Semantic widgets auto-generate accessibility trees
- **Full-screen button**: Inherently large touch target (≥48dp), easy tap
- **Screen reader**: `Semantics` widget with labels for button/status
- **Testing**: TalkBack (Android), VoiceOver (iOS) manual testing on real devices

**Pattern**:

```dart
Semantics(
  label: 'Emergency button. Tap to notify your emergency contacts.',
  hint: 'Double-tap to activate',
  button: true,
  child: EmergencyButton(onPressed: _handleTrigger),
)
```

### 8. Error Logging (Constitution Compliance)

**Decision**: Custom logger with sensitive data filtering

**Rationale**:

- **NO sensitive data**: Never log user name, phone numbers, SMS content
- **Log structure**: Error type, timestamp, stack trace (sanitized), context (e.g., "SMS send failed")
- **Development**: Log to console, production: Consider Sentry/Crashlytics with strict filtering

**Pattern**:

```dart
class Logger {
  static void error(String message, {Object? error, StackTrace? stack}) {
    // Filter: Remove any phone numbers, names from message
    final sanitized = _sanitize(message);
    debugPrint('[ERROR] $sanitized');
    // Send to crash reporting (production)
  }
  
  static String _sanitize(String message) {
    // Regex: Remove phone patterns, replace with [PHONE]
    return message.replaceAll(RegExp(r'\+?\d{10,15}'), '[PHONE]');
  }
}
```

## Technology Stack Summary

| Category | Technology | Version | Purpose |
|----------|-----------|---------|---------|
| Framework | Flutter | 3.16+ | Cross-platform mobile (iOS/Android) |
| Language | Dart | 3.2+ | Type-safe, null-safe language |
| State Management | flutter_riverpod | 2.4.0 | DI and reactive state |
| Models | freezed + json_serializable | 2.4.0 | Immutable models, serialization |
| Storage | flutter_secure_storage | 9.0.0 | Encrypted local storage |
| SMS (Android) | telephony | 0.2.0 | Native SmsManager wrapper |
| SMS (iOS) | Platform channels | - | MFMessageComposeViewController |
| Permissions | permission_handler | 11.0.0 | Runtime permission requests |
| Localization | flutter_localizations | SDK | Internationalization |
| Testing | test, flutter_test | SDK | Unit, widget, integration tests |

## Best Practices Applied

### SOLID Principles

- **Single Responsibility**: ViewModels handle UI state, Repositories handle data access
- **Open/Closed**: Repository interfaces allow multiple implementations (mock, real)
- **Liskov Substitution**: `IContactRepository` substitutable across implementations
- **Interface Segregation**: Separate interfaces for SMS and storage
- **Dependency Inversion**: ViewModels depend on repository abstractions

### Clean Architecture

- **Domain layer**: Models, repository interfaces (business rules)
- **Data layer**: Repository implementations, data sources (external concerns)
- **Presentation layer**: Views, ViewModels (UI logic)
- **Dependency flow**: Presentation → Domain ← Data (inward dependency)

### Flutter Best Practices

- Const constructors for performance (immutable widgets)
- Key widgets for list items (contact list)
- BuildContext across async gaps (widget tree stability)
- Dispose pattern for ViewModels (StateNotifier auto-disposes)

## Risk Mitigation

| Risk | Mitigation |
|------|-----------|
| iOS background SMS restriction | Acceptable for MVP: User taps "Send" in native dialog (shows clear intent). Explore background alternatives post-MVP. |
| SMS delivery failure | Offline queue with retry logic. Clear status messaging: "Queued", "Sending", "Sent", "Failed - Retry?". |
| Permission denial | Graceful degradation: Explain why permission needed, link to settings, allow retry. |
| Platform fragmentation | Integration tests on real devices (Android 7+, iOS 13+). CI/CD device farm. |
| Data corruption | Freezed immutability prevents accidental mutation. Secure storage with error handling and fallback to empty state. |

## Open Questions for Phase 1

1. ~~SMS message template format~~ → Defined in contracts phase
2. ~~Invitation SMS content~~ → Defined in contracts phase
3. ~~Contact validation rules~~ → Basic phone format validation (FR-031 placeholder)
4. ~~Error message wording~~ → Will align with non-judgmental language during implementation
