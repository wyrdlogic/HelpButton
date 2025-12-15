# Feature Specification: Emergency Support Trigger App

**Feature Branch**: `001-emergency-support-trigger`  
**Created**: 2025-12-15  
**Status**: Draft  
**Input**: Emergency Support Trigger App — one-action emergency support trigger that notifies pre-consented trusted contacts

## Clarifications

### Session 2025-12-15

- Q: How should WhatsApp notifications be implemented? → A: Remove WhatsApp entirely - keep only SMS for notifications, and call/SMS/video for contact methods. Simplifies implementation, avoids WhatsApp Business API complexity and costs.
- Q: Should automated phone calls be included as a notification method? → A: Remove automated phone calls - use SMS only for notifications. Simplifies implementation and reduces costs.
- Q: What happens if user tries to re-trigger while a request is already active? → A: Block re-trigger during active request, show "Request already active" message. Prevents confusion and duplicate notifications.
- Q: Clarify PC-005 analytics restriction scope → A: "Analytics/tracking" means third-party analytics services only. Business features (sharing status with pre-approved contacts) are NOT analytics. All data stored encrypted. Anonymous analytics only when user explicitly enables.
- Q: How should contacts communicate when mutual visibility is enabled? → A: View-only status sharing with contact details provided. Contacts see each other's status and contact information (name, phone/email) so they can coordinate via their own channels (SMS/phone). No in-app messaging.
- Q: Resolve FR-015 vs Edge Cases contradiction on re-trigger behavior → A: Apply FR-015 consistently - block all re-triggers during active request. User must cancel current request before triggering again. Simpler implementation and clearer UX.
- Q: When should emergency request transition from active to resolved? → A: Manual resolution only. User must explicitly mark request as resolved or cancel it. Gives user control, prevents premature resolution.
- Q: How should invitations be delivered to emergency contacts? → A: User selects delivery method based on available contact info. Phone only: SMS. Email only: Email. Both: User chooses (prefer SMS for immediacy). Invitation sent before contact preferences exist.
- Q: How should escalation information fields be validated? → A: Basic phone number format validation for number fields only, no geographic restrictions. Balances safety with flexibility for international formats.
- Q: What happens if network is not restored within 30 minutes of offline trigger? → A: Continue queuing indefinitely until network restored, send with timestamp. Crisis doesn't end on schedule - notifications must send when connection available.
- Q: How should cancellation be handled for contacts who haven't seen original notification? → A: Send both original notification and cancellation message together. Ensures full context - prevents confusion from receiving only cancellation.
- Q: Resolve User Story 6 "message each other" vs "no in-app messaging" contradiction → A: Remove all messaging references from User Story 6. Feature is visibility and coordination only - contacts use their own channels (phone/SMS) to communicate.
- Q: How should FR-010 contact acknowledgment actions be delivered? → A: SMS keyword replies. Contacts reply to notification SMS with keywords: "SEEN", "REACHING", or "UNAVAILABLE". Universal accessibility, no app installation required, aligns with SMS-only architecture.
- Q: How should contact confirm actual connection has been established (FR-024)? → A: Both B and C - either side can indicate connection. Contact can reply "CONNECTED" via SMS after successfully reaching user, OR user can manually mark contact as "in contact" in their app. Flexibility for both parties.
- Q: Should User Story 3 acceptance scenarios be updated to match SMS keyword implementation? → A: Yes - update all scenario language from "taps" to "replies with keyword" for accuracy. Ensures user stories reflect actual implementation mechanism.
- Q: What phone number should SMS messages be sent from? → A: User's own phone number. Personal and familiar to contacts, leverages device SMS capabilities. May require alternative keyword routing mechanism (polling user's SMS or web-based acknowledgment portal linked in SMS).
- Q: How should app-to-app communication work when both parties have the app? → A: Direct device-to-device communication (no server dependency for data exchange). Falls back to SMS if direct connection unavailable.

### Architectural Constraints

- **Serverless Architecture with Guaranteed Baseline**: Application must work without backend server dependency. SMS and phone calls via carrier network provide baseline that always works. When both user and contact have app installed, enhanced features available (instant status updates, location sharing, richer coordination) via direct device-to-device communication. Core emergency trigger always works via SMS regardless of enhanced features availability.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Emergency Contact Setup (Priority: P1)

A user in a stable mental state sets up emergency contacts who will be notified when they need support. Contacts explicitly consent to being emergency responders and choose how they want to be notified and how they'll reach the user.

**Why this priority**: Setup is the foundational requirement. Without configured contacts, the emergency trigger has no one to notify. This must work first.

**Independent Test**: Can be fully tested by creating an account, adding emergency contacts, receiving consent invitations, and confirming contacts accept with their preferred notification methods. Delivers a working emergency network even without triggering it.

**Acceptance Scenarios**:

1. **Given** user opens app for first time, **When** they begin setup, **Then** they can add contact name, phone/email, and send invitation
2. **Given** contact receives invitation SMS, **When** they reply "ACCEPT" via SMS, **Then** user sees contact marked as "Accepted" and can configure notification/contact preferences
3. **Given** contact accepts invitation, **When** acceptance completes, **Then** user sees contact marked as "Active" with their chosen methods displayed
4. **Given** contact optionally installs app and signs in, **When** app detects mutual connection, **Then** user sees enhanced indicator (e.g., "App enabled") and app-to-app features become available
5. **Given** user wants to add multiple contacts, **When** they complete adding each one, **Then** each contact goes through independent invitation/acceptance flow
6. **Given** contact declines invitation, **When** decline is registered, **Then** user sees contact marked as "Declined" with option to re-invite

---

### User Story 2 - One-Tap Emergency Trigger (Priority: P1)

User in crisis opens app and presses single button to immediately notify all emergency contacts. No confirmations, no delays, no decision-making required.

**Why this priority**: This is the core value proposition and must work alongside P1 to deliver MVP. The trigger is meaningless without contacts (P1), but contacts are meaningless without the trigger.

**Independent Test**: Can be fully tested with P1 complete. User taps button, all active emergency contacts receive immediate notifications via their chosen methods. Delivers the primary crisis support function.

**Acceptance Scenarios**:

1. **Given** user has active emergency contacts and opens app, **When** they press emergency button (single tap), **Then** all contacts receive immediate notification via their chosen methods
2. **Given** emergency trigger sent, **When** notifications are dispatched, **Then** user sees status screen showing "Your people have been notified" with per-contact status indicators
3. **Given** user has long-press enabled (optional), **When** they press and hold button for configured duration (2s/3s/5s), **Then** emergency trigger activates
4. **Given** user presses emergency button, **When** trigger activates, **Then** no confirmation dialog or delay occurs before notifications send

---

### User Story 3 - Emergency Contact Status Tracking (Priority: P2)

After triggering emergency, user sees updates as contacts acknowledge, connect, or become unavailable. Provides reassurance that help is coming without requiring action. Status updates delivered via app-to-app sync when available, SMS keywords otherwise.

**Why this priority**: Enhances P2 by providing reassurance and visibility but emergency notification works without it. Status tracking reduces anxiety during crisis.

**Independent Test**: Can be tested independently by triggering emergency (P2 complete) and observing as contacts acknowledge. Delivers peace of mind that someone is responding.

**Acceptance Scenarios**:

1. **Given** emergency triggered and contact has app, **When** contact opens app and taps acknowledgment, **Then** user sees instant status update via app-to-app sync (e.g., "🔔 Notified" → "👀 Seen")
2. **Given** emergency triggered and contact has no app, **When** contact replies via SMS with "SEEN", **Then** user sees status update when app polls SMS inbox or user refreshes
3. **Given** contact acknowledged, **When** contact indicates reaching out (via app or SMS "REACHING"), **Then** user sees status change to "📞 Connecting" with method shown (e.g., "Emily is calling")
4. **Given** contact is unavailable, **When** contact indicates unavailability (via app or SMS "UNAVAILABLE"), **Then** user sees "Peter is unavailable" without guilt language
5. **Given** contact makes actual connection, **When** contact confirms (via app or SMS "CONNECTED") or user manually marks contact as in-contact, **Then** user sees "✅ In contact" with reassurance text "You're not alone. Someone is with you."
6. **Given** no contacts have responded, **When** status screen displayed, **Then** only passive reassurance shown (no "no one responded" language, no countdown timers)

---

### User Story 4 - Intentional Cancellation with Context (Priority: P3)

User who triggered emergency by mistake or is now stable can cancel the request after 5 seconds, but must provide meaningful context to contacts explaining the cancellation.

**Why this priority**: Safety feature that prevents accidental triggers from causing unnecessary alarm, but lower priority than core trigger and status. Friction is intentional to prevent hasty cancellations during genuine crisis.

**Independent Test**: Can be tested by triggering emergency (P2) and waiting 5 seconds for cancel option to appear. Delivers thoughtful cancellation mechanism without undermining crisis support.

**Acceptance Scenarios**:

1. **Given** emergency triggered, **When** 0-4 seconds have elapsed, **Then** cancel option is not visible
2. **Given** emergency triggered, **When** 5+ seconds have elapsed, **Then** "Cancel request" option appears
3. **Given** user chooses to cancel, **When** cancel initiated, **Then** user must enter message of ≥40 characters explaining cancellation
4. **Given** user enters cancellation message, **When** message submitted, **Then** cancellation message sent to all emergency contacts as follow-up (original alert not revoked)
5. **Given** cancellation sent, **When** complete, **Then** status screen shows "Request cancelled — context shared"

---

### User Story 5 - Button Customization for Accessibility (Priority: P3)

User can customize emergency button text, color, and icon to make it personally meaningful and accessible during different cognitive states.

**Why this priority**: Personalization improves accessibility and user comfort but core functionality works with defaults. Can be added after P1-P2 are stable.

**Independent Test**: Can be tested independently by accessing settings and changing button appearance. Delivers improved UX without blocking core features.

**Acceptance Scenarios**:

1. **Given** user in settings, **When** they customize button text, **Then** home screen button displays custom text
2. **Given** user in settings, **When** they choose button color, **Then** home screen button uses selected color
3. **Given** user in settings, **When** they add optional icon, **Then** home screen button displays icon alongside text
4. **Given** user in settings, **When** they enable long-press with duration (2s/3s/5s), **Then** button requires press-and-hold to trigger (disabled by default)

---

### User Story 6 - Mutual Contact Visibility and Coordination (Priority: P3)

User can allow emergency contacts to see each other during active requests, enabling coordination without duplicate calls. Requires consent from both user and each contact. Uses app-to-app sync when contacts have app installed, SMS broadcast otherwise.

**Why this priority**: Improves coordination for complex emergencies but not required for basic crisis support. Can be added after core features work.

**Independent Test**: Can be tested by enabling mutual visibility in settings, triggering emergency (P2), and verifying contacts receive mutual visibility info. Delivers coordination capability without affecting basic trigger.

**Acceptance Scenarios**:

1. **Given** user in settings, **When** they toggle "Allow my emergency contacts to see each other during an active request", **Then** feature is enabled for future requests
2. **Given** mutual visibility enabled, **When** user sends emergency invitations, **Then** each contact is asked to consent to visibility (via app if installed, SMS reply "CONSENT"/"NOCONSENT" otherwise)
3. **Given** contact accepts visibility and has app, **When** emergency triggered, **Then** contact sees real-time list in app of other notified contacts with names, phone numbers, and current status
4. **Given** contact accepts visibility without app, **When** emergency triggered, **Then** contact receives SMS listing other notified contacts with names and phone numbers
5. **Given** emergency active with visibility, **When** contact status changes, **Then** app users see instant updates, SMS-only contacts receive periodic SMS updates with current coordination status
6. **Given** mutual visibility enabled, **When** no emergency active, **Then** contacts receive no information about each other (visibility only during active requests)

---

### User Story 7 - Escalation Information Sharing (Priority: P3)

User optionally provides emergency numbers (medical, police, family) during setup. Contacts see this information during active emergency to guide their response if they cannot reach user directly.

**Why this priority**: Helpful safety net but not required for basic emergency notification. User may not have or want to provide this information initially.

**Independent Test**: Can be tested by adding escalation info in settings, triggering emergency (P2), and confirming contacts see this guidance. Delivers additional safety layer without blocking core functionality.

**Acceptance Scenarios**:

1. **Given** user in setup, **When** they reach escalation information section, **Then** all fields are optional (primary medical emergency, general emergency 112/911, police, fire, family/next of kin, nearby helper, other numbers)
2. **Given** user provides escalation info, **When** emergency triggered, **Then** contacts see escalation information in notification as guidance
3. **Given** contact views escalation info, **When** displayed, **Then** framed as guidance not instruction (e.g., "If you can't reach them, consider...")
4. **Given** user has not provided escalation info, **When** emergency triggered, **Then** contacts do not see empty/missing escalation section

---

### Edge Cases

- What happens when user has no internet connection during emergency trigger? (Deliver via SMS fallback if phone network available, otherwise queue and send when connection restored with timestamp)
- How does system handle contact who blocks app notifications? (Contact marked as "Unreachable" during setup verification, user warned to add alternative contact)
- What if user triggers emergency then immediately closes app? (Notifications already sent, status updates continue in background, user can reopen anytime to see status)
- What if contact's phone is off or unreachable? (System shows "Pending" status, attempts delivery multiple times over 30 minutes, eventually shows "Delivery delayed" without alarming user)
- How does system prevent accidental triggers? (Long-press option available but disabled by default, large single-tap button requires intentional press, cancellation available after 5 seconds)
- What if user wants to remove a contact mid-crisis? (Contact removal disabled during active emergency, user must wait until request cancelled or resolved)
- How does consent withdrawal work for contacts? (Contact can revoke consent anytime, immediately removes them from user's emergency network, user notified to add replacement)

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow user to add emergency contacts with name and contact information (phone/email)
- **FR-002**: System MUST allow user to select invitation delivery method (SMS if phone provided, email if email provided, user chooses if both provided)
- **FR-003**: System MUST allow contact to accept invitation via SMS reply ("ACCEPT"), then user configures notification and contact methods in app based on contact's available info
- **FR-004**: System MUST allow user to configure contact methods for reaching user (phone call/SMS/video call) based on accepted contact's information
- **FR-005**: System MUST display full-screen single button on home screen with no other UI elements (post-setup)
- **FR-006**: System MUST trigger emergency notification immediately upon button press (single tap by default)
- **FR-007**: System MUST send notifications to all active emergency contacts using tiered delivery: push notification (Tier 3) if contact has app, followed immediately by SMS (Tier 1) to ensure delivery; contacts without app receive SMS only
- **FR-008**: System MUST display status screen after trigger showing "Your people have been notified" and per-contact status
- **FR-009**: System MUST support per-contact status indicators (⏳ Pending, 🔔 Notified, 👀 Seen, 📞 Connecting, ✅ In contact)
- **FR-010**: System MUST allow contacts to acknowledge emergency via multiple methods: (a) app-to-app instant acknowledgment if contact has app installed (Tier 2), (b) SMS keyword replies ("SEEN", "REACHING", "UNAVAILABLE", "CONNECTED") included in emergency SMS (Tier 1 fallback)
- **FR-011**: System MUST sync status updates via app-to-app data connection when available (instant updates); fall back to polling device SMS inbox for keyword replies if contact doesn't have app; allow manual status updates as final fallback
- **FR-012**: System MUST hide cancel option for first 5 seconds after trigger
- **FR-013**: System MUST require ≥40 character message when user cancels emergency request
- **FR-014**: System MUST send cancellation message to all contacts as follow-up (original alert not revoked); if contact hasn't seen original notification, send both together
- **FR-015**: System MUST block re-trigger attempts during active request and show "Request already active" message
- **FR-016**: System MUST allow user to customize button text, color, and optional icon
- **FR-017**: System MUST support optional long-press activation (2s/3s/5s durations, disabled by default)
- **FR-018**: System MUST allow user to toggle mutual contact visibility during active requests
- **FR-019**: System MUST require per-contact consent for visibility to other contacts (via app UI if installed, SMS reply "CONSENT"/"NOCONSENT" otherwise)
- **FR-020**: System MUST share mutual visibility via app-to-app sync (real-time contact list with live status updates) when contacts have app; fall back to SMS broadcast (periodic updates with contact names/numbers/status) for contacts without app
- **FR-021**: System MUST restrict mutual visibility to active emergency periods only
- **FR-022**: System MUST allow user to optionally provide escalation information during setup (all fields optional)
- **FR-023**: System MUST show escalation information to contacts during active emergency framed as guidance
- **FR-024**: System MUST display reassurance text "You're not alone. Someone is with you." when contact confirms connection
- **FR-025**: System MUST avoid guilt/urgency language in all user-facing text
- **FR-026**: System MUST suppress "read but no action" states (raw read receipts never shown)
- **FR-027**: System MUST log all consent grants with timestamp, version, and exact text shown
- **FR-028**: System MUST allow contacts to revoke consent at any time with immediate effect
- **FR-029**: System MUST persist user's customization choices and contact list locally on device
- **FR-030**: System MUST allow user to manually mark emergency request as resolved (no automatic resolution)
- **FR-031**: System MUST validate escalation information phone number fields using basic format validation without geographic restrictions
- **FR-032**: System MUST allow user to manually update individual contact status to "in contact" when connection is established
- **FR-033**: System MUST send SMS messages (invitations, emergency notifications, cancellations) from user's phone number using device SMS capabilities; include keyword instructions and full context (user name, timestamp, escalation info if provided)
- **FR-035**: System MUST automatically detect acknowledgment keywords when technically possible; degrade gracefully to manual status updates if automatic detection unavailable
- **FR-036**: System MUST enable instant status updates, location sharing, and coordination features when both user and contact have app installed via direct device-to-device communication (no server dependency); fall back to SMS-based updates if direct connection unavailable
- **FR-037**: System MUST send push notifications (Tier 3) to contacts with app installed for instant wake-up; always follow with SMS (Tier 1) to guarantee delivery regardless of push notification success

### Privacy & Consent Requirements *(mandatory for features handling personal data)*

- **PC-001**: System MUST NOT store personal data unless user explicitly requests storage (emergency contacts require explicit opt-in)
- **PC-002**: Personal data MUST be stored locally on device in encrypted form
- **PC-003**: Network transmission MUST use strong encryption
- **PC-004**: System MUST obtain clear, specific consent before collecting contact information
- **PC-005**: Consent MUST include: purpose (emergency notification), duration (until revoked), sharing details (only with chosen emergency contacts), and withdrawal method
- **PC-006**: Users MUST be able to view all stored data about themselves at any time
- **PC-007**: Users MUST be able to export data in portable formats (JSON, CSV) - contact list, consent records, trigger history
- **PC-008**: Users MUST be able to delete any or all data with immediate effect
- **PC-009**: Third-party data (emergency contacts) requires consent from all parties - contacts must accept invitation
- **PC-010**: **GATE: Sensitive personal information MUST NEVER be logged** (passwords, health data, personal identifiers, emergency reasons)

### Accessibility Requirements *(mandatory for all UI features)*

- **AX-001**: All interactive elements MUST have ≥44×44pt (iOS) / 48×48dp (Android) touch targets - emergency button MUST be full-screen
- **AX-002**: Emergency trigger accessible within ≤2 taps (open app + press button = 2 taps) - critical function priority
- **AX-003**: Content MUST use non-judgmental, affirming language - avoid "failure", "abandoned", medicalized terms; use supportive framing

### Localization & Theming Requirements *(mandatory)*

- **LT-001**: System MUST support user-customizable button (text, colors, icon) per FR-015

### Error Resilience Requirements *(mandatory)*

- **ER-001**: Input validation MUST occur at all boundaries (contact info, cancellation message length)
- **ER-002**: Error messages MUST be non-technical, supportive, and actionable - e.g., "We couldn't send the message. Check your internet connection and try again."
- **ER-003**: Feature MUST degrade gracefully when dependencies unavailable - SMS fallback if internet down, queue notifications if network intermittent
- **ER-004**: **GATE: Sensitive personal information MUST NEVER be logged** (emergency reasons, cancellation messages, personal identifiers)

### Mobile-First Requirements *(mandatory)*

- **MF-001**: Optimize for mobile constraints (battery, bandwidth, intermittent connectivity) - critical for emergency app reliability
- **MF-002**: Notify users when internet/signal is poor or missing - show "Connection limited. Notifications queued and will send when restored."
- **MF-003**: No infinite spinners - provide clear status updates - show contact delivery status instead of generic loading
- **MF-004**: Communicate efficiently to avoid delays at critical moments - minimize payload size for emergency notifications

### Key Entities

- **User**: Person who sets up emergency contacts and triggers support requests. Attributes: account ID, customization preferences (button text/color/icon, long-press settings), mutual visibility preference, escalation information (optional)
- **Emergency Contact**: Pre-consented trusted person who receives emergency notifications. Attributes: name, contact information (phone/email), consent status (pending/accepted/declined/revoked), consent timestamp, notification method chosen (SMS), contact methods chosen (call/SMS/video), mutual visibility consent
- **Emergency Request**: Triggered support request. Attributes: request ID, user ID, trigger timestamp, status (active/cancelled/resolved), cancellation message (if cancelled), per-contact delivery/acknowledgment status
- **Consent Record**: Explicit consent grant from emergency contact. Attributes: contact ID, consent timestamp, consent version, exact text shown, chosen notification/contact methods, revocation timestamp (if revoked)
- **Status Update**: Contact acknowledgment during active request. Attributes: contact ID, request ID, update timestamp, status type (seen/connecting/unavailable/in-contact), method used (call/SMS/video)

## Assumptions *(optional)*

### Infrastructure & Dependencies

- **Communication Reliability Strategy**:
  - **Baseline (Always Works)**: SMS via carrier network + direct phone calls. Zero server dependency. Emergency SMS includes acknowledgment keyword instructions. App automatically detects keyword replies when possible.
  - **Enhanced Features (When Available)**: When both user and contact have app installed, direct device-to-device communication enables instant status updates, location sharing, and richer coordination. Falls back to SMS if unavailable.
  - **Instant Notifications (Optional)**: Platform push notifications wake contact's app immediately when installed, always backed by SMS guarantee.
  - **Guarantee**: Core emergency trigger always works via SMS/calls regardless of enhanced features.
  
- **Graceful Degradation**: Enhanced features fall back to baseline. If direct device connection fails, SMS keywords work. If push notifications fail, SMS still delivers. If automatic keyword detection unavailable, manual status updates work. Emergency trigger always succeeds via baseline SMS/calls.

- **No App Installation Required for Contacts**: Contacts without app receive SMS notifications with keyword instructions and respond via SMS reply or direct call. Contacts with app get enhanced experience (instant updates, push notifications, richer UI) but all features work without app.

- **Data Storage**: All data stored locally encrypted on device. Optional: when device-to-device connection established, ephemeral data sync for active emergencies only. No persistent cloud storage.

- **Invitation Acceptance Flow**: Contact receives invitation SMS, replies "ACCEPT" to confirm consent. User configures preferences in app. If contact installs app later, mutual connection detected automatically and enhanced features activate.

- **App-to-App Connection Discovery**: When contact installs app after accepting invitation, apps automatically detect mutual presence and enable enhanced features. SMS remains fallback.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: User can complete emergency contact setup (invite, consent, confirmation) in under 5 minutes per contact
- **SC-002**: Emergency trigger sends notifications to all active contacts within 3 seconds of button press (no user-facing delay)
- **SC-003**: 95% of emergency notifications successfully delivered to contacts within 10 seconds on stable network
- **SC-004**: User sees first contact status update (seen/connecting) within 30 seconds of trigger on average
- **SC-005**: Zero user-facing errors or crashes during emergency trigger flow (100% reliability requirement for crisis tool)
- **SC-006**: Emergency button accessible and triggerable in under 2 seconds from app launch (open + tap)
- **SC-007**: Cancellation flow requires minimum 40 characters, preventing hasty cancellations without meaningful context
- **SC-008**: Contact invitation acceptance rate >70% (measure of clear consent communication and value proposition)
- **SC-009**: App functions offline for trigger action (queues notifications indefinitely, delivers with timestamp when network restored)
- **SC-010**: 90% of users successfully complete button customization without help documentation (intuitive UX measure)
