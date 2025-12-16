# Contract: ISmsRepository

**Phase 1 Output** | **Interface Definition**

## Purpose

Abstraction for SMS sending functionality. Separates domain logic from platform-specific SMS implementations (Android SmsManager, iOS MFMessageComposeViewController).

---

## Interface Definition

```dart
import '../models/emergency_request.dart';

/// Repository interface for SMS sending operations.
/// 
/// Implementations must handle platform differences:
/// - Android: Direct SMS send via telephony package (SmsManager)
/// - iOS: Present native message compose UI via platform channels
/// 
/// Implementations must ensure:
/// - No sensitive data in error logs (sanitize phone numbers)
/// - Offline queueing with retry logic
/// - Permission handling (Android SEND_SMS)
abstract class ISmsRepository {
  /// Sends an SMS to a single recipient.
  /// 
  /// Parameters:
  /// - [phoneNumber]: Recipient's phone number (E.164 format recommended)
  /// - [message]: SMS text content (160 chars recommended, multi-part handled by platform)
  /// 
  /// Returns [SmsResult] with success/failure status and optional error message.
  /// 
  /// Platform behavior:
  /// - **Android**: Attempts immediate send via SmsManager. Returns success/failure based on platform response.
  /// - **iOS**: Presents MFMessageComposeViewController with pre-filled content. User must tap "Send". Returns success if dialog presented, failure if unavailable (simulator).
  /// 
  /// Throws [PermissionDeniedException] if Android SEND_SMS permission not granted.
  /// Throws [SmsException] on platform errors (no SMS capability, invalid phone number format).
  Future<SmsResult> sendSms({
    required String phoneNumber,
    required String message,
  });

  /// Sends SMS to multiple recipients (emergency trigger scenario).
  /// 
  /// Parameters:
  /// - [recipients]: List of (phoneNumber, message) tuples
  /// 
  /// Returns [BatchSmsResult] with per-recipient outcomes.
  /// 
  /// Behavior:
  /// - Attempts send to all recipients sequentially
  /// - Continues on individual failures (partial success allowed)
  /// - Aggregates results into BatchSmsResult
  /// 
  /// Throws [PermissionDeniedException] if permissions denied (Android).
  Future<BatchSmsResult> sendBatchSms({
    required List<SmsRecipient> recipients,
  });

  /// Checks if SMS sending is available on this device.
  /// 
  /// Returns true if:
  /// - Android: SEND_SMS permission granted
  /// - iOS: MFMessageComposeViewController available (false on simulator)
  /// 
  /// Use this for pre-flight checks before attempting sendSms.
  Future<bool> isSmsAvailable();

  /// Requests SMS permission (Android only, no-op on iOS).
  /// 
  /// Returns [PermissionResult] with granted/denied/permanentlyDenied status.
  /// 
  /// Platform behavior:
  /// - **Android**: Triggers system permission dialog for SEND_SMS
  /// - **iOS**: No-op, returns granted (no permission needed for MFMessageComposeViewController)
  Future<PermissionResult> requestSmsPermission();
}
```

---

## Data Types

### SmsRecipient

```dart
/// Represents a single SMS recipient with personalized message.
@freezed
class SmsRecipient with _$SmsRecipient {
  const factory SmsRecipient({
    required String phoneNumber,
    required String message,
  }) = _SmsRecipient;
}
```

### SmsResult

```dart
/// Result of a single SMS send operation.
@freezed
class SmsResult with _$SmsResult {
  const factory SmsResult.success() = SmsSuccess;
  
  const factory SmsResult.failure({
    required String errorMessage,
    SmsErrorType? errorType,
  }) = SmsFailure;
}

enum SmsErrorType {
  permissionDenied,
  networkUnavailable,
  invalidPhoneNumber,
  platformUnavailable, // iOS simulator, airplane mode
  unknown,
}
```

### BatchSmsResult

```dart
/// Result of batch SMS send (multiple recipients).
@freezed
class BatchSmsResult with _$BatchSmsResult {
  const factory BatchSmsResult({
    required int totalRecipients,
    required int successCount,
    required int failureCount,
    required List<SmsRecipientResult> results,
  }) = _BatchSmsResult;
}

@freezed
class SmsRecipientResult with _$SmsRecipientResult {
  const factory SmsRecipientResult({
    required String phoneNumber,
    required SmsResult result,
  }) = _SmsRecipientResult;
}
```

### PermissionResult

```dart
/// Result of SMS permission request.
enum PermissionResult {
  granted,
  denied,
  permanentlyDenied, // User selected "Don't ask again" (Android)
}
```

---

## Exception Types

```dart
/// Thrown when SMS permission is denied (Android only)
class PermissionDeniedException implements Exception {
  final String message;
  
  PermissionDeniedException(this.message);
  
  @override
  String toString() => 'PermissionDeniedException: $message';
}

/// Thrown on SMS platform errors
class SmsException implements Exception {
  final String message;
  final Object? originalError;
  
  SmsException(this.message, [this.originalError]);
  
  @override
  String toString() => 'SmsException: $message';
}
```

---

## Usage Example

```dart
// In TriggerViewModel
class TriggerViewModel extends StateNotifier<TriggerState> {
  final IContactRepository _contactRepo;
  final ISmsRepository _smsRepo;

  TriggerViewModel(this._contactRepo, this._smsRepo)
      : super(TriggerState.initial());

  Future<void> triggerEmergency() async {
    // 1. Check SMS availability
    final isSmsAvailable = await _smsRepo.isSmsAvailable();
    if (!isSmsAvailable) {
      final permissionResult = await _smsRepo.requestSmsPermission();
      if (permissionResult != PermissionResult.granted) {
        state = state.copyWith(
          error: 'SMS permission is needed to notify your contacts. '
                 'You can enable it in Settings.',
        );
        return;
      }
    }

    // 2. Load active contacts
    final contacts = await _contactRepo.getActiveContacts();
    if (contacts.isEmpty) {
      state = state.copyWith(
        error: 'No emergency contacts available. Add contacts in Setup.',
      );
      return;
    }

    // 3. Create SMS recipients
    final userProfile = await _contactRepo.getUserProfile();
    final timestamp = DateTime.now();
    final recipients = contacts.map((contact) {
      final message = _buildEmergencyMessage(
        userName: userProfile!.userName,
        timestamp: timestamp,
        contactMethods: contact.contactMethods,
      );
      return SmsRecipient(phoneNumber: contact.phoneNumber, message: message);
    }).toList();

    // 4. Send batch SMS
    state = state.copyWith(status: TriggerStatus.sending);
    
    try {
      final result = await _smsRepo.sendBatchSms(recipients: recipients);
      
      if (result.successCount == result.totalRecipients) {
        state = state.copyWith(
          status: TriggerStatus.delivered,
          sentCount: result.successCount,
        );
      } else if (result.successCount > 0) {
        state = state.copyWith(
          status: TriggerStatus.partialFailure,
          sentCount: result.successCount,
          failedCount: result.failureCount,
        );
      } else {
        state = state.copyWith(
          status: TriggerStatus.failed,
          error: 'Failed to notify contacts. Check network connection.',
        );
      }
    } on SmsException catch (e) {
      state = state.copyWith(
        status: TriggerStatus.failed,
        error: 'SMS error: ${e.message}',
      );
    }
  }

  String _buildEmergencyMessage({
    required String userName,
    required DateTime timestamp,
    required List<ContactMethod> contactMethods,
  }) {
    final timeStr = DateFormat.jm().format(timestamp); // e.g., "3:45 PM"
    final methodsStr = contactMethods.map((m) {
      switch (m) {
        case ContactMethod.call: return 'Call';
        case ContactMethod.sms: return 'SMS';
        case ContactMethod.video: return 'Video';
      }
    }).join(', ');
    
    return '$userName needs support right now.\n'
           'Sent at $timeStr\n\n'
           'Preferred contact: $methodsStr';
  }
}
```

---

## Implementation Notes

### Platform-Specific Behavior

#### Android Implementation

```dart
class AndroidSmsRepository implements ISmsRepository {
  final Telephony telephony = Telephony.instance;

  @override
  Future<SmsResult> sendSms({
    required String phoneNumber,
    required String message,
  }) async {
    try {
      await telephony.sendSms(
        to: phoneNumber,
        message: message,
      );
      return SmsResult.success();
    } catch (e) {
      return SmsResult.failure(
        errorMessage: 'Failed to send SMS',
        errorType: _mapErrorType(e),
      );
    }
  }

  @override
  Future<bool> isSmsAvailable() async {
    return await Permission.sms.isGranted;
  }

  @override
  Future<PermissionResult> requestSmsPermission() async {
    final status = await Permission.sms.request();
    if (status.isGranted) return PermissionResult.granted;
    if (status.isPermanentlyDenied) return PermissionResult.permanentlyDenied;
    return PermissionResult.denied;
  }
}
```

#### iOS Implementation

```dart
class IosSmsRepository implements ISmsRepository {
  final MethodChannel _channel = MethodChannel('com.helpbutton/sms');

  @override
  Future<SmsResult> sendSms({
    required String phoneNumber,
    required String message,
  }) async {
    try {
      // Calls Swift code: MFMessageComposeViewController
      final result = await _channel.invokeMethod('sendSms', {
        'phoneNumber': phoneNumber,
        'message': message,
      });
      
      return result == true
          ? SmsResult.success()
          : SmsResult.failure(
              errorMessage: 'User cancelled message',
              errorType: SmsErrorType.unknown,
            );
    } catch (e) {
      return SmsResult.failure(
        errorMessage: 'SMS not available on this device',
        errorType: SmsErrorType.platformUnavailable,
      );
    }
  }

  @override
  Future<bool> isSmsAvailable() async {
    try {
      return await _channel.invokeMethod('canSendSms') as bool;
    } catch (_) {
      return false; // Simulator
    }
  }

  @override
  Future<PermissionResult> requestSmsPermission() async {
    return PermissionResult.granted; // No permission needed on iOS
  }
}
```

### Error Logging

- **NEVER log** phone numbers in error messages
- Sanitize: Replace phone patterns with `[PHONE_REDACTED]`
- Log only: error type, timestamp, operation name

### Testing Strategy

- **Unit tests**: Mock ISmsRepository, verify ViewModel logic
- **Integration tests**: Test on real devices (Android 7+, iOS 13+)
- **Edge cases**: Airplane mode, permission denied, invalid phone numbers

---

## Test Doubles

### Mock Implementation

```dart
class MockSmsRepository implements ISmsRepository {
  bool shouldSucceed = true;
  List<SmsRecipient> sentMessages = [];

  @override
  Future<SmsResult> sendSms({
    required String phoneNumber,
    required String message,
  }) async {
    sentMessages.add(SmsRecipient(phoneNumber: phoneNumber, message: message));
    
    return shouldSucceed
        ? SmsResult.success()
        : SmsResult.failure(errorMessage: 'Mock error', errorType: SmsErrorType.unknown);
  }

  @override
  Future<BatchSmsResult> sendBatchSms({
    required List<SmsRecipient> recipients,
  }) async {
    int successCount = 0;
    final results = <SmsRecipientResult>[];
    
    for (final recipient in recipients) {
      final result = await sendSms(
        phoneNumber: recipient.phoneNumber,
        message: recipient.message,
      );
      results.add(SmsRecipientResult(
        phoneNumber: recipient.phoneNumber,
        result: result,
      ));
      if (result is SmsSuccess) successCount++;
    }
    
    return BatchSmsResult(
      totalRecipients: recipients.length,
      successCount: successCount,
      failureCount: recipients.length - successCount,
      results: results,
    );
  }

  @override
  Future<bool> isSmsAvailable() async => true;

  @override
  Future<PermissionResult> requestSmsPermission() async =>
      PermissionResult.granted;
}
```
