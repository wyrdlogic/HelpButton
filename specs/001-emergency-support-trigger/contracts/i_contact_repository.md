# Contract: IContactRepository

**Phase 1 Output** | **Interface Definition**

## Purpose

Abstraction for managing emergency contact persistence and retrieval. Separates domain logic from storage implementation details (secure storage, caching, serialization).

---

## Interface Definition

```dart
import '../models/user_profile.dart';
import '../models/emergency_contact.dart';

/// Repository interface for emergency contact and user profile management.
/// 
/// Implementations must ensure:
/// - Data persistence survives app restarts
/// - Thread-safe operations (async/await)
/// - Encryption at rest (platform secure storage)
/// - No sensitive data in error logs
abstract class IContactRepository {
  /// Loads the current user profile.
  /// 
  /// Returns null if no profile exists (first-run scenario).
  /// 
  /// Throws [StorageException] on read errors (corrupted data, permission issues).
  Future<UserProfile?> getUserProfile();

  /// Saves the user profile (first-run setup).
  /// 
  /// Parameters:
  /// - [userName]: Display name for SMS personalization (1-50 chars)
  /// - [phoneNumber]: User's phone number (E.164 recommended)
  /// 
  /// Throws [ValidationException] if userName is empty or phoneNumber invalid.
  /// Throws [StorageException] on write errors.
  Future<void> saveUserProfile({
    required String userName,
    required String phoneNumber,
  });

  /// Loads all emergency contacts (all consent statuses).
  /// 
  /// Returns empty list if no contacts exist.
  /// 
  /// Throws [StorageException] on read errors.
  Future<List<EmergencyContact>> getAllContacts();

  /// Loads only contacts with active consent.
  /// 
  /// Filters contacts where consentStatus == ConsentStatus.active.
  /// Returns empty list if no active contacts exist.
  /// 
  /// Throws [StorageException] on read errors.
  Future<List<EmergencyContact>> getActiveContacts();

  /// Adds a new emergency contact (generates UUID, sets pendingInvite status).
  /// 
  /// Parameters:
  /// - [name]: Contact's display name (1-100 chars)
  /// - [phoneNumber]: Contact's phone number (E.164 recommended)
  /// - [contactMethods]: Preferred communication methods (at least one required)
  /// 
  /// Returns the created EmergencyContact with generated ID and timestamp.
  /// 
  /// Throws [ValidationException] if name empty, phoneNumber invalid, or contactMethods empty.
  /// Throws [StorageException] on write errors.
  Future<EmergencyContact> addContact({
    required String name,
    required String phoneNumber,
    required List<ContactMethod> contactMethods,
  });

  /// Updates an existing emergency contact.
  /// 
  /// Parameters:
  /// - [contact]: Updated contact object with same ID as existing entry
  /// 
  /// Throws [NotFoundException] if contact with given ID doesn't exist.
  /// Throws [StorageException] on write errors.
  Future<void> updateContact(EmergencyContact contact);

  /// Grants consent for a contact (sets status to active, updates timestamp).
  /// 
  /// Parameters:
  /// - [contactId]: UUID of the contact to update
  /// 
  /// Throws [NotFoundException] if contact doesn't exist.
  /// Throws [StorageException] on write errors.
  Future<void> grantConsent(String contactId);

  /// Revokes consent for a contact (sets status to revoked, updates timestamp).
  /// 
  /// Parameters:
  /// - [contactId]: UUID of the contact to update
  /// 
  /// Throws [NotFoundException] if contact doesn't exist.
  /// Throws [StorageException] on write errors.
  Future<void> revokeConsent(String contactId);

  /// Deletes a contact permanently.
  /// 
  /// Parameters:
  /// - [contactId]: UUID of the contact to delete
  /// 
  /// Throws [NotFoundException] if contact doesn't exist.
  /// Throws [StorageException] on write errors.
  Future<void> deleteContact(String contactId);
}
```

---

## Exception Types

```dart
/// Base exception for repository operations
abstract class RepositoryException implements Exception {
  final String message;
  final Object? originalError;
  
  RepositoryException(this.message, [this.originalError]);
  
  @override
  String toString() => 'RepositoryException: $message';
}

/// Thrown when data validation fails
class ValidationException extends RepositoryException {
  ValidationException(String message, [Object? originalError])
      : super(message, originalError);
  
  @override
  String toString() => 'ValidationException: $message';
}

/// Thrown when requested entity not found
class NotFoundException extends RepositoryException {
  NotFoundException(String message, [Object? originalError])
      : super(message, originalError);
  
  @override
  String toString() => 'NotFoundException: $message';
}

/// Thrown when storage read/write fails
class StorageException extends RepositoryException {
  StorageException(String message, [Object? originalError])
      : super(message, originalError);
  
  @override
  String toString() => 'StorageException: $message';
}
```

---

## Usage Example

```dart
// In ViewModel
class SetupViewModel extends StateNotifier<SetupState> {
  final IContactRepository _contactRepo;

  SetupViewModel(this._contactRepo) : super(SetupState.initial());

  Future<void> addContact(String name, String phone) async {
    try {
      final contact = await _contactRepo.addContact(
        name: name,
        phoneNumber: phone,
        contactMethods: [ContactMethod.call, ContactMethod.sms],
      );
      
      // Send invitation SMS via ISmsRepository
      // Update state with new contact
      
    } on ValidationException catch (e) {
      state = state.copyWith(error: e.message);
    } on StorageException catch (e) {
      state = state.copyWith(error: 'Failed to save contact. Please try again.');
    }
  }
}
```

---

## Implementation Notes

### Data Persistence

- **Storage backend**: flutter_secure_storage (iOS Keychain, Android EncryptedSharedPreferences)
- **Serialization**: JSON via Freezed toJson/fromJson methods
- **Storage keys**:
  - `user_profile`: UserProfile JSON string
  - `emergency_contacts`: JSON array of EmergencyContact objects

### Thread Safety

- All methods return `Future<T>`, ensuring async execution on isolate
- flutter_secure_storage is thread-safe (platform native APIs handle concurrency)

### Error Handling

- **Never log** phone numbers, user names, or contact names in exceptions
- Log only: operation type (e.g., "saveUserProfile"), timestamp, error type
- Sanitize stack traces before sending to crash reporting

### Validation Rules

- **userName**: Non-empty, ≤50 chars
- **phoneNumber**: E.164 regex `/^\+?[1-9]\d{1,14}$/` (international format recommended, not enforced for MVP)
- **contactMethods**: At least one method in list

---

## Test Doubles

### Mock Implementation

```dart
class MockContactRepository implements IContactRepository {
  final Map<String, EmergencyContact> _contacts = {};
  UserProfile? _userProfile;

  @override
  Future<UserProfile?> getUserProfile() async => _userProfile;

  @override
  Future<void> saveUserProfile({
    required String userName,
    required String phoneNumber,
  }) async {
    _userProfile = UserProfile(userName: userName, phoneNumber: phoneNumber);
  }

  @override
  Future<List<EmergencyContact>> getAllContacts() async =>
      _contacts.values.toList();

  @override
  Future<List<EmergencyContact>> getActiveContacts() async =>
      _contacts.values
          .where((c) => c.consentStatus == ConsentStatus.active)
          .toList();

  @override
  Future<EmergencyContact> addContact({
    required String name,
    required String phoneNumber,
    required List<ContactMethod> contactMethods,
  }) async {
    final contact = EmergencyContact(
      id: 'mock-${_contacts.length}',
      name: name,
      phoneNumber: phoneNumber,
      consentStatus: ConsentStatus.pendingInvite,
      consentTimestamp: DateTime.now(),
      contactMethods: contactMethods,
    );
    _contacts[contact.id] = contact;
    return contact;
  }

  // ... other methods
}
```
