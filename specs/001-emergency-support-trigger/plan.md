# Implementation Plan: Emergency Support Trigger App

**Branch**: `001-emergency-support-trigger` | **Date**: 2025-12-15 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-emergency-support-trigger/spec.md`

## Summary

**Primary Requirement**: One-tap emergency support trigger that notifies pre-consented trusted contacts via SMS using serverless architecture.

**MVP Scope**: User setup (name + emergency contacts with phone numbers) → single-tap trigger → SMS notifications sent from user's phone number.

**Technical Approach**: Flutter mobile app (iOS/Android) with local-first architecture using device native SMS API, Riverpod for state management, Freezed for immutable models, platform secure storage for encrypted persistence. Zero backend dependency.

## Technical Context

**Language/Version**: Dart 3.2+ / Flutter 3.16+  
**Primary Dependencies**:

- `flutter_riverpod` ^2.4.0 (DI and state management)
- `freezed` ^2.4.0 + `json_serializable` ^6.7.0 (immutable models)
- `flutter_sms` ^2.3.0 or `telephony` ^0.2.0 (Android SMS)
- `message_ui` via platform channels (iOS SMS via MFMessageComposeViewController)
- `flutter_secure_storage` ^9.0.0 (encrypted local storage)
- `permission_handler` ^11.0.0 (SMS permission management)

**Storage**: Platform secure storage (iOS Keychain, Android EncryptedSharedPreferences) for contact list, user name, consent records. No cloud/remote storage.

**Testing**:

- Unit tests: `test` package with Riverpod test utilities
- Widget tests: `flutter_test` with mocked providers
- Integration tests: `integration_test` package on real devices for SMS flow
- Accessibility: Screen reader and TalkBack testing on physical devices

**Target Platform**:

- Android 7.0+ (API 24+) - native SmsManager
- iOS 13.0+ - MessageUI framework via platform channels

**Project Type**: Mobile (cross-platform Flutter)

**Performance Goals**:

- Button tap to SMS send: <3 seconds
- UI frame rate: 60 FPS minimum
- App launch to home screen: <2 seconds cold start
- Setup flow completion: <5 minutes per contact

**Constraints**:

- **Serverless**: Zero backend infrastructure - all logic on device
- **Offline-capable**: Core trigger must work without internet
- **SMS-only**: Device native SMS API (no third-party gateway services)
- **Local-first**: All data encrypted on device
- **WCAG 2.2 AA**: Full accessibility compliance

**Scale/Scope**:

- MVP: 2 screens (setup, trigger status)
- ~5-10 emergency contacts per user typical
- Single-user device-local app (no sync/multi-device)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Verify compliance with HelpButton Constitution (`.specify/memory/constitution.md`):

- [x] **Non-Judgmental Language**: All SMS messages use supportive, affirming language. Status screen says "Your people have been notified" (positive framing). No judgment terms.
- [x] **Privacy First**: No advertising. Local encrypted storage only (flutter_secure_storage). SMS sent from user's device (no backend). User name collected with consent during setup. Contact consent tracked with timestamps (FR-027).
- [x] **Transparency**: Users can view contact list (FR-029), delete contacts (PC-008), export data (PC-007 - future). No analytics in MVP. SMS content transparent (user name + timestamp).
- [x] **Zero-Friction Accessibility**: Emergency trigger = 2 taps (open app + tap button per FR-006, AX-002). Single-tap button (no long-press in MVP). Full-screen button (AX-001). Offline queuing (SC-009).
- [x] **Localization & Theming**: Strings externalized via Flutter's `intl` package. User name personalizes experience. RTL support via Flutter framework. (Full localization post-MVP)
- [x] **Code Documentation Standards**: Comments will explain business rationale only (e.g., "Queue SMS offline to ensure delivery during crisis"). No issue references in code.
- [x] **Internationalization**: SMS messages include user name for context. Phone number formatting respects locale (FR-031 - future). Cultural sensitivity in user-facing text.
- [x] **AI-Agent Testing**: Test scenarios will be designed and approved before implementation. Test code follows SOLID principles. Failing tests never bypassed without human approval.
- [x] **Framework Best Practices**: SOLID principles mandatory. Repository pattern for data access. MVVM architecture. Riverpod for DI. Freezed for immutability. Flutter best practices followed.
- [x] **Opinionated Architecture**: MVVM (Views + ViewModels + Models), Repository pattern (ContactRepository, SmsRepository), Abstraction-first (define interfaces before implementation), Clean Architecture (business logic independent of UI/data layers).
- [x] **Error Resilience**: Comprehensive error handling for SMS failures, permission denials, storage errors. Graceful degradation (offline queuing). No crashes. NO sensitive data in logs (FR-000 name excluded from error logs).
- [x] **Mobile-First**: Flutter targets Android/iOS. Touch targets ≥48dp. Status screen shows clear delivery status (no spinners). Offline queuing with clear messaging. Network state detection.

**Architecture Verification**:

- ✅ MVVM: `SetupViewModel`, `TriggerViewModel` manage UI state; `ContactModel`, `EmergencyRequestModel` represent business entities
- ✅ Repository: `ContactRepository` abstracts storage, `SmsRepository` abstracts SMS sending
- ✅ Abstraction-First: Define `IContactRepository`, `ISmsService` interfaces before implementations
- ✅ Clean Architecture: Domain layer (models, repositories) independent of UI layer (views, viewmodels) and data layer (storage, SMS platform channels)

**Gate Status**: ✅ **PASS** - All constitution principles satisfied in MVP design.

## Project Structure

### Documentation (this feature)

```text
specs/001-emergency-support-trigger/
├── plan.md              # This file
├── research.md          # Phase 0: Technology decisions and patterns
├── data-model.md        # Phase 1: Entity models and relationships
├── quickstart.md        # Phase 1: Developer setup and run instructions
├── contracts/           # Phase 1: Repository and service interfaces
└── tasks.md             # Phase 2: Implementation checklist (created by /speckit.tasks)
```

### Source Code (repository root)

```text
lib/
├── main.dart                         # App entry point, providers setup
├── core/
│   ├── di/                          # Dependency injection container
│   │   └── providers.dart           # Riverpod provider definitions
│   ├── constants/
│   │   └── app_constants.dart       # SMS templates, validation rules
│   └── utils/
│       ├── logger.dart              # Logging (NO sensitive data)
│       └── validators.dart          # Phone number, name validation
├── domain/
│   ├── models/                      # Freezed immutable models
│   │   ├── user_profile.dart       # User(name)
│   │   ├── emergency_contact.dart   # EmergencyContact(name, phone, status, consent)
│   │   └── emergency_request.dart   # EmergencyRequest(id, timestamp, contacts)
│   └── repositories/                # Abstract repository interfaces
│       ├── i_contact_repository.dart
│       └── i_sms_repository.dart
├── data/
│   ├── repositories/                # Concrete repository implementations
│   │   ├── contact_repository_impl.dart
│   │   └── sms_repository_impl.dart
│   ├── datasources/                 # Platform-specific data sources
│   │   ├── local/
│   │   │   └── secure_storage_datasource.dart
│   │   └── platform/
│   │       ├── android_sms_datasource.dart
│   │       └── ios_sms_datasource.dart (platform channel)
│   └── dto/                         # Data transfer objects for serialization
│       └── contact_dto.dart
├── presentation/
│   ├── viewmodels/                  # Riverpod StateNotifier view models
│   │   ├── setup_viewmodel.dart
│   │   └── trigger_viewmodel.dart
│   ├── screens/
│   │   ├── setup_screen.dart        # User Story 1: Contact setup
│   │   └── trigger_screen.dart      # User Story 2: Emergency button + status
│   ├── widgets/
│   │   ├── contact_list_item.dart
│   │   ├── emergency_button.dart    # Full-screen tap target
│   │   └── status_indicator.dart
│   └── l10n/                        # Localization
│       ├── app_en.arb
│       └── app_localizations.dart
└── platform/                         # Platform channels for iOS SMS
    └── ios_message_channel.dart

test/
├── unit/
│   ├── domain/
│   │   └── models/
│   │       └── emergency_contact_test.dart
│   ├── data/
│   │   └── repositories/
│   │       ├── contact_repository_test.dart
│   │       └── sms_repository_test.dart
│   └── presentation/
│       └── viewmodels/
│           ├── setup_viewmodel_test.dart
│           └── trigger_viewmodel_test.dart
├── widget/
│   └── screens/
│       ├── setup_screen_test.dart
│       └── trigger_screen_test.dart
└── integration/
    └── emergency_flow_test.dart     # Full setup → trigger → SMS flow

android/
└── app/
    └── src/main/kotlin/.../MainActivity.kt  # SMS permission handling

ios/
└── Runner/
    ├── AppDelegate.swift
    └── MessageComposerController.swift     # MFMessageComposeViewController
```

**Structure Decision**: Mobile cross-platform (Flutter) with Clean Architecture. Three layers:

1. **Domain**: Business logic, models, repository interfaces (platform-agnostic)
2. **Data**: Repository implementations, platform-specific data sources, storage
3. **Presentation**: UI (Views), ViewModels (Riverpod StateNotifiers), widgets

Riverpod providers in `core/di/` for dependency injection. Platform channels in `platform/` for iOS SMS. Freezed models ensure immutability and type safety.

---

## Phase 0: Research Guidance

**Output File**: `research.md` (completed, see [research.md](./research.md))

**Research Complete**: All technology choices resolved:

1. ✅ Flutter SMS sending (telephony for Android, platform channels for iOS MessageUI)
2. ✅ Encrypted local storage (flutter_secure_storage wrapping iOS Keychain and Android EncryptedSharedPreferences)
3. ✅ State management architecture (Riverpod 2.4+ with StateNotifier ViewModels)
4. ✅ Immutable models (Freezed 2.4+ with json_serializable)
5. ✅ SMS permission handling (permission_handler with just-in-time requests)
6. ✅ Offline queueing strategy (in-memory queue with persistent recovery)
7. ✅ Accessibility approach (Flutter Semantics + TalkBack/VoiceOver manual testing)
8. ✅ Error logging patterns (custom logger with sensitive data filtering)

**Key Decisions**:

- **Android SMS**: `telephony` package (direct SmsManager access)
- **iOS SMS**: Platform channels to `MFMessageComposeViewController` (user must tap "Send" - acceptable for emergency context)
- **Storage Format**: JSON serialization of domain models, encrypted via platform secure storage
- **Architecture Pattern**: Clean Architecture (Domain/Data/Presentation) with MVVM presentation layer
- **Risk Mitigation**: Documented iOS background SMS restriction, offline queue retry logic, permission denial graceful degradation

---

## Phase 1: Design & Contracts

**Output Files**:

- `data-model.md` (completed, see [data-model.md](./data-model.md))
- `contracts/` directory (completed, see [contracts/](./contracts/))
- `quickstart.md` (completed, see [quickstart.md](./quickstart.md))

### Data Model Summary

**Entities Defined**:

1. **UserProfile**: `userName`, `phoneNumber` (identity)
2. **EmergencyContact**: `id`, `name`, `phoneNumber`, `consentStatus` (enum), `consentTimestamp`, `contactMethods` (list)
3. **EmergencyRequest**: `id`, `timestamp`, `smsQueue` (list of PendingSms), `status` (enum)

**Freezed Models**: All entities implemented as Freezed classes with JSON serialization. Enums defined for `ConsentStatus` (pendingInvite, awaitingReply, active, revoked), `ContactMethod` (call, sms, video), `RequestStatus` (queued, sending, delivered, partialFailure).

**SMS Templates**: Defined for invitation ("Hi [Name], [UserName] has added you...") and emergency notification ("[UserName] needs support right now. Sent at [Time]").

### Contract Interfaces

**Repository Abstractions**:

1. **IContactRepository**:
   - Methods: `getUserProfile()`, `saveUserProfile()`, `getAllContacts()`, `getActiveContacts()`, `addContact()`, `updateContact()`, `grantConsent()`, `revokeConsent()`, `deleteContact()`
   - Exceptions: `ValidationException`, `NotFoundException`, `StorageException`
   - Test doubles: `MockContactRepository` provided

2. **ISmsRepository**:
   - Methods: `sendSms()`, `sendBatchSms()`, `isSmsAvailable()`, `requestSmsPermission()`
   - Result types: `SmsResult` (union: Success/Failure), `BatchSmsResult` (per-recipient status), `PermissionResult` (enum)
   - Exceptions: `PermissionDeniedException`, `SmsException`
   - Test doubles: `MockSmsRepository` provided

**Platform-Specific Implementations**: Android uses `telephony` package, iOS uses platform channels to Swift code (`AppDelegate.swift` with `MFMessageComposeViewControllerDelegate`).

### Quickstart Guide

**Developer Setup Complete**:

- Prerequisites: Flutter 3.16+, Dart 3.2+, Android SDK 24+, iOS SDK 13+
- Dependency installation: `flutter pub get` → `build_runner` for Freezed code generation
- Android configuration: `AndroidManifest.xml` permissions (`SEND_SMS`, `READ_PHONE_STATE`), minSdkVersion 24
- iOS configuration: `Info.plist` usage descriptions, `AppDelegate.swift` platform channel setup
- Testing strategy: Unit tests (ViewModels), widget tests (UI), integration tests (real device SMS flow)
- Common issues documented: build_runner conflicts, permission denials, platform-specific debugging

---

## Phase 2: Implementation Workflow

**Next Step**: Run `/speckit.tasks` to generate `tasks.md` with granular implementation checklist.

### Recommended Implementation Order

#### Milestone 1: Foundation (Domain Layer)

1. Define Freezed models in `lib/domain/models/`:
   - `user_profile.dart`
   - `emergency_contact.dart`
   - `emergency_request.dart`
2. Define repository interfaces in `lib/domain/repositories/`:
   - `i_contact_repository.dart`
   - `i_sms_repository.dart`
3. Run `build_runner` to generate Freezed code
4. Write unit tests for models (immutability, serialization)

#### Milestone 2: Data Layer (Storage & SMS)

5. Implement `SecureStorageDataSource` in `lib/data/datasources/local/`
6. Implement `ContactRepositoryImpl` using secure storage
7. Implement `AndroidSmsDataSource` (telephony package)
8. Implement `IosSmsDataSource` (platform channel + Swift code in `ios/Runner/AppDelegate.swift`)
9. Implement `SmsRepositoryImpl` with platform routing
10. Write unit tests for repositories with mocked data sources

#### Milestone 3: Presentation Layer (Setup Flow)

11. Implement `SetupViewModel` in `lib/presentation/viewmodels/`
    - State: `SetupState` (Freezed model)
    - Actions: `saveUserProfile()`, `addContact()`, `sendInvitation()`, `updateContactStatus()`
12. Implement `SetupScreen` in `lib/presentation/screens/`
    - Form for user name + phone number (first run)
    - Contact list display
    - Add contact dialog
13. Implement widgets: `ContactListItem`, input fields with validation
14. Write ViewModel unit tests, widget tests for setup screen

#### Milestone 4: Presentation Layer (Trigger Flow)

15. Implement `TriggerViewModel` in `lib/presentation/viewmodels/`
    - State: `TriggerState` (Freezed model)
    - Actions: `triggerEmergency()`, `retryFailedSms()`
16. Implement `TriggerScreen` in `lib/presentation/screens/`
    - Full-screen emergency button (AX-001)
    - Status screen showing "Your people have been notified" with contact list
17. Implement `EmergencyButton` widget (≥48dp touch target, Semantics for screen readers)
18. Implement `StatusIndicator` widget (queued/sending/delivered/failed states)
19. Write ViewModel unit tests, widget tests for trigger screen

#### Milestone 5: Dependency Injection & Main

20. Define Riverpod providers in `lib/core/di/providers.dart`:
    - `secureStorageProvider`
    - `contactRepositoryProvider`
    - `smsRepositoryProvider`
    - `setupViewModelProvider`
    - `triggerViewModelProvider`
21. Implement `main.dart` with `ProviderScope` and navigation setup
22. Add app constants in `lib/core/constants/app_constants.dart` (SMS templates)
23. Add validators in `lib/core/utils/validators.dart` (phone number regex, name length)

#### Milestone 6: Platform Configuration

24. Configure Android:
    - Update `AndroidManifest.xml` with SMS permissions
    - Set minSdkVersion 24 in `build.gradle`
25. Configure iOS:
    - Add `NSContactsUsageDescription` to `Info.plist`
    - Implement Swift platform channel in `AppDelegate.swift`
26. Test permission flows on real devices

#### Milestone 7: Integration Testing & Polish

27. Write integration test (`test/integration/emergency_flow_test.dart`):
    - Test: Setup user → Add contact → Trigger → Verify SMS sent
28. Test accessibility:
    - TalkBack (Android): Verify button labeled, navigation clear
    - VoiceOver (iOS): Verify all actions accessible
29. Test offline queueing:
    - Enable airplane mode → Trigger → Verify queue persists → Re-enable network → Verify retry
30. Performance testing:
    - Measure button-to-SMS latency (<3s target)
    - Profile memory usage
    - Test with 10 contacts (stress test)

#### Milestone 8: Error Handling & Logging

31. Implement `Logger` in `lib/core/utils/logger.dart` with sensitive data filtering
32. Add error boundaries in ViewModels (try-catch with user-friendly messages)
33. Test error scenarios:
    - Permission denied → Show settings link
    - SMS send failure → Show retry option
    - Storage corruption → Reset to empty state with warning
34. Verify NO sensitive data in logs (automated test)

### Testing Strategy

**Unit Tests** (Run: `flutter test test/unit/`):

- **Models**: Immutability, equality, serialization/deserialization
- **ViewModels**: State transitions, business logic, error handling
- **Repositories**: Data persistence, retrieval, validation

**Widget Tests** (Run: `flutter test test/widget/`):

- **SetupScreen**: Form validation, contact list rendering, add contact dialog
- **TriggerScreen**: Button press triggers ViewModel action, status display updates
- **Widgets**: `ContactListItem`, `EmergencyButton`, `StatusIndicator`

**Integration Tests** (Run: `flutter test integration_test/ -d <device>`):

- **Full flow**: Setup → Add contact → Trigger → Verify SMS sent
- **Offline flow**: Trigger without network → Queue persists → Retry on reconnection
- **Permission flow**: Deny permission → Show error → Grant permission → Retry success

**Accessibility Tests** (Manual):

- **Screen reader**: Navigate app with TalkBack/VoiceOver, verify all actions accessible
- **Touch targets**: Verify emergency button ≥48dp, all interactive elements meet WCAG 2.2 AA
- **Contrast**: Verify text/background contrast ratios (use accessibility scanner)

---

## Risk Assessment & Mitigation

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| **iOS background SMS restriction** | High | Medium | Acceptable for MVP: User taps "Send" in native dialog (clear consent). Document limitation. Explore future alternatives (CallKit integration). |
| **Android permission denial** | Medium | High | Graceful degradation: Clear error message with link to Settings. Retry flow after permission granted. Store queue until permission available. |
| **SMS delivery failure** | Medium | High | Offline queue with retry logic. Status screen shows per-contact delivery status. Allow manual retry. Log failures (no PII). |
| **Platform fragmentation** | Medium | Medium | Target Android 7+ and iOS 13+ (99%+ market coverage). Integration tests on real devices. CI/CD device farm for automated testing. |
| **Data corruption (storage)** | Low | High | Freezed immutability prevents accidental mutation. flutter_secure_storage with error handling. Fallback to empty state with warning (rare edge case). |
| **Performance degradation (large contact lists)** | Low | Low | MVP scope: 5-10 contacts typical. Profile with 50 contacts (stress test). Optimize rendering if needed (ListView.builder with keys). |
| **Accessibility compliance failure** | Low | High | Manual testing with TalkBack/VoiceOver on real devices. Use Flutter Semantics widgets. Automated contrast checks. WCAG 2.2 AA checklist. |

---

## Success Criteria

### Functional (from spec.md)

- ✅ FR-000: User name collected during first-run setup
- ✅ FR-001: Add emergency contacts (name + phone number)
- ✅ FR-002: SMS invitation sent on contact addition
- ✅ FR-003: Consent granted via SMS reply "ACCEPT"
- ✅ FR-004: Configure contact methods (call, SMS, video)
- ✅ FR-005: Full-screen emergency button
- ✅ FR-006: Immediate trigger on single button press
- ✅ FR-007: SMS sent with user name and timestamp
- ✅ FR-008: Status screen shows "Your people have been notified" with contact list
- ✅ FR-027: Log consent grants with timestamp
- ✅ FR-028: Allow consent revocation
- ✅ FR-029: Persist contact list in platform secure storage

### Non-Functional

- **Performance**: Button tap to SMS send <3 seconds (average 5 contacts)
- **Accessibility**: WCAG 2.2 AA compliant (manual audit + automated checks)
- **Privacy**: Zero data leakage in logs (automated test verifies no phone numbers logged)
- **Error Resilience**: Zero crashes during emergency trigger flow (tested with monkey testing)
- **Offline Capability**: Emergency trigger works without network, queues SMS for later delivery

### Constitution Compliance

- **Non-Judgmental Language**: All UI text reviewed by human, no stigmatizing terms
- **Privacy First**: Local-only storage, no analytics, no backend calls (verified via network monitoring)
- **Transparency**: Users can view all stored data (contact list screen)
- **Zero-Friction**: 2-tap emergency trigger (open app + tap button, measured in integration test)

---

## Post-MVP Enhancements (Future)

**Documented in spec.md "Future Features (Post-MVP)"**:

- User Stories 3-7: Check-in flow, status updates, app-to-app messaging, long-press voice note
- FR-009 to FR-037: Media attachments, voice notes, status indicators, rich contacts, etc.
- Advanced features: Multi-language support, theming, widget, wearable integration

**Phase 2 Complete**: Plan document finished. Ready for task breakdown (`/speckit.tasks`) and implementation.
