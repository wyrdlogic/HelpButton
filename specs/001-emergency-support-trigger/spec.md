# Feature Specification: Emergency Support Trigger App

**Feature Branch**: `001-emergency-support-trigger`  
**Created**: 2025-12-15  
**Status**: Draft  
**Input**: Emergency Support Trigger App — one-action emergency support trigger that notifies pre-consented trusted contacts

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Emergency Contact Setup (Priority: P1)

A user in a stable mental state sets up emergency contacts who will be notified when they need support. Contacts explicitly consent to being emergency responders and choose how they want to be notified and how they'll reach the user.

**Why this priority**: Setup is the foundational requirement. Without configured contacts, the emergency trigger has no one to notify. This must work first.

**Independent Test**: Can be fully tested by creating an account, adding emergency contacts, receiving consent invitations, and confirming contacts accept with their preferred notification methods. Delivers a working emergency network even without triggering it.

**Acceptance Scenarios**:

1. **Given** user opens app for first time, **When** they begin setup, **Then** they can add contact name, phone/email, and send invitation
2. **Given** contact receives invitation, **When** they open invite link, **Then** they can accept and choose notification methods (SMS/WhatsApp/Phone) and contact methods (Call/WhatsApp/SMS/Video)
3. **Given** contact accepts invitation, **When** acceptance completes, **Then** user sees contact marked as "Active" with their chosen methods displayed
4. **Given** user wants to add multiple contacts, **When** they complete adding each one, **Then** each contact goes through independent invitation/acceptance flow
5. **Given** contact declines invitation, **When** decline is registered, **Then** user sees contact marked as "Declined" with option to re-invite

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

After triggering emergency, user sees real-time updates as contacts acknowledge, connect, or become unavailable. Provides reassurance that help is coming without requiring action.

**Why this priority**: Enhances P2 by providing reassurance and visibility but emergency notification works without it. Status tracking reduces anxiety during crisis.

**Independent Test**: Can be tested independently by triggering emergency (P2 complete) and observing as contacts acknowledge via notification. Delivers peace of mind that someone is responding.

**Acceptance Scenarios**:

1. **Given** emergency triggered, **When** contact taps "I've seen this" in notification, **Then** user sees contact status change from "🔔 Notified" to "👀 Seen"
2. **Given** contact acknowledged, **When** contact taps "I'm reaching out now", **Then** user sees contact status change to "📞 Connecting" with method shown (e.g., "Emily is calling")
3. **Given** contact is unavailable, **When** contact taps "I'm unavailable — finding help", **Then** user sees "Peter is unavailable" without guilt language
4. **Given** contact makes actual connection, **When** contact confirms connection, **Then** user sees "✅ In contact" with method and reassurance text "You're not alone. Someone is with you."
5. **Given** no contacts have responded, **When** status screen displayed, **Then** only passive reassurance shown (no "no one responded" language, no countdown timers)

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

### User Story 6 - Mutual Contact Visibility (Priority: P3)

User can allow emergency contacts to see and message each other during active requests, enabling coordination without duplicate calls. Requires consent from both user and each contact.

**Why this priority**: Improves coordination for complex emergencies but not required for basic crisis support. Can be added after core features work.

**Independent Test**: Can be tested by enabling mutual visibility in settings, triggering emergency (P2), and verifying contacts can see each other's status. Delivers coordination capability without affecting basic trigger.

**Acceptance Scenarios**:

1. **Given** user in settings, **When** they toggle "Allow my emergency contacts to see and message each other during an active request", **Then** feature is enabled for future requests
2. **Given** mutual visibility enabled, **When** user sends emergency invitations, **Then** each contact is asked to opt into being visible to other contacts
3. **Given** contact accepts visibility, **When** emergency triggered, **Then** consenting contacts can see who else was notified and their current engagement state
4. **Given** emergency active with visibility, **When** one contact is reaching out, **Then** other contacts see "Emily is calling" to prevent duplicates
5. **Given** mutual visibility enabled, **When** no emergency active, **Then** contacts cannot see each other (visibility only during active requests)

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
- How does system handle rapid repeated triggers? (First trigger sends notifications, subsequent triggers within 5 minutes add timestamp note "Additional request sent" but don't spam contacts)
- What if contact's phone is off or unreachable? (System shows "Pending" status, attempts delivery multiple times over 30 minutes, eventually shows "Delivery delayed" without alarming user)
- How does system prevent accidental triggers? (Long-press option available but disabled by default, large single-tap button requires intentional press, cancellation available after 5 seconds)
- What if user wants to remove a contact mid-crisis? (Contact removal disabled during active emergency, user must wait until request cancelled or resolved)
- How does consent withdrawal work for contacts? (Contact can revoke consent anytime, immediately removes them from user's emergency network, user notified to add replacement)

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow user to add emergency contacts with name and contact information (phone/email)
- **FR-002**: System MUST send invitation to each emergency contact for explicit consent
- **FR-003**: System MUST allow contact to accept invitation and choose notification methods (SMS/WhatsApp/automated phone call)
- **FR-004**: System MUST allow contact to choose contact methods to reach user (phone call/WhatsApp/SMS/video call)
- **FR-005**: System MUST display full-screen single button on home screen with no other UI elements (post-setup)
- **FR-006**: System MUST trigger emergency notification immediately upon button press (single tap by default)
- **FR-007**: System MUST send notifications to all active emergency contacts via their chosen methods without delay or confirmation
- **FR-008**: System MUST display status screen after trigger showing "Your people have been notified" and per-contact status
- **FR-009**: System MUST support per-contact status indicators (⏳ Pending, 🔔 Notified, 👀 Seen, 📞 Connecting, ✅ In contact)
- **FR-010**: System MUST allow contacts to acknowledge via notification with actions: "I've seen this", "I'm reaching out now", "I'm unavailable — finding help"
- **FR-011**: System MUST update user's status screen in real-time as contacts acknowledge
- **FR-012**: System MUST hide cancel option for first 5 seconds after trigger
- **FR-013**: System MUST require ≥40 character message when user cancels emergency request
- **FR-014**: System MUST send cancellation message to all contacts as follow-up (original alert not revoked)
- **FR-015**: System MUST allow user to customize button text, color, and optional icon
- **FR-016**: System MUST support optional long-press activation (2s/3s/5s durations, disabled by default)
- **FR-017**: System MUST allow user to toggle mutual contact visibility during active requests
- **FR-018**: System MUST require per-contact consent for visibility to other contacts
- **FR-019**: System MUST show contacts who else was notified and their status when mutual visibility enabled
- **FR-020**: System MUST restrict mutual visibility to active emergency periods only
- **FR-021**: System MUST allow user to optionally provide escalation information during setup (all fields optional)
- **FR-022**: System MUST show escalation information to contacts during active emergency framed as guidance
- **FR-023**: System MUST display reassurance text "You're not alone. Someone is with you." when contact confirms connection
- **FR-024**: System MUST avoid guilt/urgency language in all user-facing text
- **FR-025**: System MUST suppress "read but no action" states (raw read receipts never shown)
- **FR-026**: System MUST log all consent grants with timestamp, version, and exact text shown
- **FR-027**: System MUST allow contacts to revoke consent at any time with immediate effect
- **FR-028**: System MUST persist user's customization choices and contact list locally on device

### Privacy & Consent Requirements *(mandatory for features handling personal data)*

- **PC-001**: System MUST NOT store personal data unless user explicitly requests storage (emergency contacts require explicit opt-in)
- **PC-002**: Personal data MUST be stored locally on device in encrypted form
- **PC-003**: Network transmission MUST use encrypted channels (TLS 1.3+)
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
- **Emergency Contact**: Pre-consented trusted person who receives emergency notifications. Attributes: name, contact information (phone/email), consent status (pending/accepted/declined/revoked), consent timestamp, notification methods chosen (SMS/WhatsApp/phone), contact methods chosen (call/WhatsApp/SMS/video), mutual visibility consent
- **Emergency Request**: Triggered support request. Attributes: request ID, user ID, trigger timestamp, status (active/cancelled/resolved), cancellation message (if cancelled), per-contact delivery/acknowledgment status
- **Consent Record**: Explicit consent grant from emergency contact. Attributes: contact ID, consent timestamp, consent version, exact text shown, chosen notification/contact methods, revocation timestamp (if revoked)
- **Status Update**: Contact acknowledgment during active request. Attributes: contact ID, request ID, update timestamp, status type (seen/connecting/unavailable/in-contact), method used (call/WhatsApp/SMS/video)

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
- **SC-009**: App functions offline for trigger action (queues notifications, delivers when network restored within 30 minutes)
- **SC-010**: 90% of users successfully complete button customization without help documentation (intuitive UX measure)
