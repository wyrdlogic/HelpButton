# Quickstart Guide: Emergency Support Trigger MVP

**Phase 1 Output** | **Developer Setup Instructions**

## Prerequisites

### Required Software

- **Flutter SDK**: 3.16.0 or higher ([Install Guide](https://docs.flutter.dev/get-started/install))
- **Dart SDK**: 3.2.0 or higher (bundled with Flutter)
- **IDE**: VS Code with Flutter extension OR Android Studio with Flutter plugin
- **Platform SDKs**:
  - Android: Android SDK 24+ (Android 7.0 Nougat), Android Studio
  - iOS: Xcode 15+, macOS 13+ (for iOS development)

### System Requirements

- **macOS**: 13.0+ (for iOS development)
- **Windows**: 10+ (for Android development)
- **Linux**: Ubuntu 20.04+ (for Android development)

---

## Initial Setup

### 1. Clone Repository

```bash
git clone <repository-url>
cd HelpButton
git checkout 001-emergency-support-trigger
```

### 2. Verify Flutter Installation

```bash
flutter doctor -v
```

**Expected output**: All checkmarks for Flutter, Android toolchain (or Xcode for iOS), and IDE.

### 3. Install Dependencies

```bash
flutter pub get
```

**Core dependencies installed**:

- `flutter_riverpod: ^2.4.0` - State management
- `freezed_annotation: ^2.4.0` - Immutable models
- `json_annotation: ^4.8.1` - JSON serialization
- `flutter_secure_storage: ^9.0.0` - Encrypted storage
- `telephony: ^0.2.0` - Android SMS (Android only)
- `permission_handler: ^11.0.0` - Runtime permissions

**Dev dependencies**:

- `build_runner: ^2.4.0` - Code generation
- `freezed: ^2.4.0` - Model generation
- `json_serializable: ^6.7.0` - JSON codegen

### 4. Generate Code (Freezed models)

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

**Generates**: `*.freezed.dart` and `*.g.dart` files for domain models.

---

## Platform Configuration

### Android Setup

#### 1. Update `android/app/src/main/AndroidManifest.xml`

Add SMS permissions:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- Add these permissions -->
    <uses-permission android:name="android.permission.SEND_SMS"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
    
    <application>
        <!-- Existing activity config -->
    </application>
</manifest>
```

#### 2. Update `android/app/build.gradle`

Set minimum SDK version:

```gradle
android {
    defaultConfig {
        minSdkVersion 24  // Android 7.0+
        targetSdkVersion 34
        // other configs
    }
}
```

#### 3. Test on Device or Emulator

```bash
flutter devices  # List connected devices
flutter run -d <device-id>  # Run on specific device
```

**Note**: SMS sending requires a real device with SIM card. Emulator will fail silently.

---

### iOS Setup

#### 1. Configure `ios/Runner/Info.plist`

Add contact access descriptions (required by App Store):

```xml
<dict>
    <!-- Add these entries -->
    <key>NSContactsUsageDescription</key>
    <string>HelpButton needs access to send emergency SMS notifications to your contacts.</string>
    
    <!-- Existing entries -->
</dict>
```

#### 2. Create Platform Channel (MessageUI Bridge)

**File**: `lib/platform/ios_message_channel.dart`

```dart
import 'package:flutter/services.dart';

class IosMessageChannel {
  static const MethodChannel _channel = MethodChannel('com.helpbutton/sms');

  static Future<bool> canSendSms() async {
    try {
      return await _channel.invokeMethod('canSendSms') as bool;
    } catch (_) {
      return false;
    }
  }

  static Future<bool> sendSms({
    required String phoneNumber,
    required String message,
  }) async {
    try {
      return await _channel.invokeMethod('sendSms', {
        'phoneNumber': phoneNumber,
        'message': message,
      }) as bool;
    } catch (_) {
      return false;
    }
  }
}
```

**File**: `ios/Runner/AppDelegate.swift`

```swift
import UIKit
import Flutter
import MessageUI

@UIApplicationMain
@objc class AppDelegate: FlutterAppDelegate, MFMessageComposeViewControllerDelegate {
  private var flutterResult: FlutterResult?
  
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    let controller = window?.rootViewController as! FlutterViewController
    let smsChannel = FlutterMethodChannel(
      name: "com.helpbutton/sms",
      binaryMessenger: controller.binaryMessenger
    )
    
    smsChannel.setMethodCallHandler { [weak self] (call, result) in
      switch call.method {
      case "canSendSms":
        result(MFMessageComposeViewController.canSendText())
      case "sendSms":
        self?.sendSms(call: call, result: result)
      default:
        result(FlutterMethodNotImplemented)
      }
    }
    
    GeneratedPluginRegistrant.register(with: self)
    return super.application(application, didFinishLaunchingWithOptions: launchOptions)
  }
  
  private func sendSms(call: FlutterMethodCall, result: @escaping FlutterResult) {
    guard MFMessageComposeViewController.canSendText() else {
      result(false)
      return
    }
    
    guard let args = call.arguments as? [String: String],
          let phoneNumber = args["phoneNumber"],
          let message = args["message"] else {
      result(false)
      return
    }
    
    let controller = window?.rootViewController as! FlutterViewController
    let messageVC = MFMessageComposeViewController()
    messageVC.recipients = [phoneNumber]
    messageVC.body = message
    messageVC.messageComposeDelegate = self
    
    self.flutterResult = result
    controller.present(messageVC, animated: true, completion: nil)
  }
  
  func messageComposeViewController(
    _ controller: MFMessageComposeViewController,
    didFinishWith result: MessageComposeResult
  ) {
    controller.dismiss(animated: true) {
      self.flutterResult?(result == .sent)
      self.flutterResult = nil
    }
  }
}
```

#### 3. Test on Simulator or Device

```bash
open ios/Runner.xcworkspace  # Open in Xcode
# Select target device/simulator, press Run (Cmd+R)
```

**Note**: iOS Simulator cannot send real SMS. Use physical device for full testing.

---

## Running the App

### Development Mode (Hot Reload)

```bash
flutter run --debug
```

**Features**:

- Hot reload (press `r` in terminal)
- Hot restart (press `R` in terminal)
- DevTools debugging

### Profile Mode (Performance Testing)

```bash
flutter run --profile
```

**Use for**: Performance testing, FPS measurement, memory profiling.

### Release Mode (Production Build)

```bash
# Android APK
flutter build apk --release

# iOS App Store
flutter build ios --release
```

---

## Testing

### Unit Tests (Domain Logic)

```bash
flutter test test/unit/
```

**Tests**: ViewModels, repositories, business logic.

### Widget Tests (UI Components)

```bash
flutter test test/widget/
```

**Tests**: Individual screens, widgets, user interactions.

### Integration Tests (End-to-End)

```bash
# Android device
flutter test integration_test/ -d <android-device-id>

# iOS device
flutter test integration_test/ -d <ios-device-id>
```

**Tests**: Full user flows (Setup → Trigger → SMS sent).

### Run All Tests

```bash
flutter test
```

---

## Project Structure Overview

```
lib/
├── core/
│   ├── di/                     # Riverpod providers
│   ├── constants/              # App constants
│   └── utils/                  # Helper functions
├── domain/
│   ├── models/                 # Freezed models (UserProfile, EmergencyContact, etc.)
│   └── repositories/           # Repository interfaces (IContactRepository, ISmsRepository)
├── data/
│   ├── repositories/           # Repository implementations
│   └── datasources/            # Platform data sources (storage, SMS)
├── presentation/
│   ├── viewmodels/             # StateNotifiers (SetupViewModel, TriggerViewModel)
│   ├── screens/                # Full-screen pages (SetupScreen, TriggerScreen)
│   ├── widgets/                # Reusable UI components
│   └── l10n/                   # Localization files
└── platform/
    └── ios_message_channel.dart # iOS platform channel (SMS)

test/
├── unit/                       # Unit tests (ViewModels, repos)
├── widget/                     # Widget tests (screens, components)
└── integration_test/           # E2E tests
```

---

## Common Issues & Solutions

### Issue: `build_runner` fails with "Conflicting outputs"

**Solution**:

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

### Issue: Android SMS permission not working

**Checklist**:

1. Verify `AndroidManifest.xml` has `SEND_SMS` permission
2. Test on real device with SIM card (not emulator)
3. Check `permission_handler` is requesting permission at runtime

### Issue: iOS SMS not presenting dialog

**Checklist**:

1. Verify `AppDelegate.swift` has `MFMessageComposeViewController` setup
2. Test on physical device (simulator cannot send SMS)
3. Check `Info.plist` has `NSContactsUsageDescription` (may be required)

### Issue: `flutter_secure_storage` crashes on Android

**Solution**: Ensure minSdkVersion ≥ 18 in `android/app/build.gradle`.

### Issue: Hot reload breaks after Freezed model changes

**Solution**: Perform hot restart (`R` in terminal) or re-run `build_runner`.

---

## Development Workflow

### 1. Create Feature Branch

```bash
git checkout -b feature/setup-screen
```

### 2. Implement Feature

- Add/modify models in `lib/domain/models/`
- Run `build_runner` to generate code
- Implement ViewModel in `lib/presentation/viewmodels/`
- Create UI in `lib/presentation/screens/`

### 3. Write Tests

- Unit tests for ViewModels
- Widget tests for UI components
- Integration test for user flow

### 4. Run Tests & Verify

```bash
flutter test
flutter analyze  # Static analysis
flutter run --profile  # Performance check
```

### 5. Commit & Push

```bash
git add .
git commit -m "feat: Add setup screen with contact list"
git push origin feature/setup-screen
```

---

## Next Steps

1. **Review Specification**: Read [spec.md](spec.md) for MVP requirements
2. **Review Data Model**: See [data-model.md](data-model.md) for entities
3. **Review Contracts**: See [contracts/](contracts/) for repository interfaces
4. **Review Plan**: See [plan.md](plan.md) for architecture and implementation strategy
5. **Start Implementation**: Begin with domain models, then repositories, then ViewModels, then UI

---

## Resources

- [Flutter Documentation](https://docs.flutter.dev/)
- [Riverpod Documentation](https://riverpod.dev/)
- [Freezed Package](https://pub.dev/packages/freezed)
- [flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage)
- [telephony Package](https://pub.dev/packages/telephony)
- [iOS MessageUI Framework](https://developer.apple.com/documentation/messageui)

---

## Support

For questions or issues:

1. Check [Common Issues](#common-issues--solutions) section above
2. Review [spec.md](spec.md) for functional requirements
3. Review [plan.md](plan.md) for architecture decisions
4. Consult constitution at [.specify/memory/constitution.md](../../.specify/memory/constitution.md)
