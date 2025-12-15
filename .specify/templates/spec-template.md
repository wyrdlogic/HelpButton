# Feature Specification: [FEATURE NAME]

**Feature Branch**: `[###-feature-name]`  
**Created**: [DATE]  
**Status**: Draft  
**Input**: User description: "$ARGUMENTS"

## User Scenarios & Testing *(mandatory)*

<!--
  IMPORTANT: User stories should be PRIORITIZED as user journeys ordered by importance.
  Each user story/journey must be INDEPENDENTLY TESTABLE - meaning if you implement just ONE of them,
  you should still have a viable MVP (Minimum Viable Product) that delivers value.
  
  Assign priorities (P1, P2, P3, etc.) to each story, where P1 is the most critical.
  Think of each story as a standalone slice of functionality that can be:
  - Developed independently
  - Tested independently
  - Deployed independently
  - Demonstrated to users independently
-->

### User Story 1 - [Brief Title] (Priority: P1)

[Describe this user journey in plain language]

**Why this priority**: [Explain the value and why it has this priority level]

**Independent Test**: [Describe how this can be tested independently - e.g., "Can be fully tested by [specific action] and delivers [specific value]"]

**Acceptance Scenarios**:

1. **Given** [initial state], **When** [action], **Then** [expected outcome]
2. **Given** [initial state], **When** [action], **Then** [expected outcome]

---

### User Story 2 - [Brief Title] (Priority: P2)

[Describe this user journey in plain language]

**Why this priority**: [Explain the value and why it has this priority level]

**Independent Test**: [Describe how this can be tested independently]

**Acceptance Scenarios**:

1. **Given** [initial state], **When** [action], **Then** [expected outcome]

---

### User Story 3 - [Brief Title] (Priority: P3)

[Describe this user journey in plain language]

**Why this priority**: [Explain the value and why it has this priority level]

**Independent Test**: [Describe how this can be tested independently]

**Acceptance Scenarios**:

1. **Given** [initial state], **When** [action], **Then** [expected outcome]

---

[Add more user stories as needed, each with an assigned priority]

### Edge Cases

<!--
  ACTION REQUIRED: The content in this section represents placeholders.
  Fill them out with the right edge cases.
-->

- What happens when [boundary condition]?
- How does system handle [error scenario]?

## Requirements *(mandatory)*

<!--
  ACTION REQUIRED: The content in this section represents placeholders.
  Fill them out with the right functional requirements.
-->

### Functional Requirements

- **FR-001**: System MUST [specific capability, e.g., "allow users to create accounts"]
- **FR-002**: System MUST [specific capability, e.g., "validate email addresses"]  
- **FR-003**: Users MUST be able to [key interaction, e.g., "reset their password"]
- **FR-004**: System MUST [data requirement, e.g., "persist user preferences"]
- **FR-005**: System MUST [behavior, e.g., "log all security events"]

*Example of marking unclear requirements:*

- **FR-006**: System MUST authenticate users via [NEEDS CLARIFICATION: auth method not specified - email/password, SSO, OAuth?]
- **FR-007**: System MUST retain user data for [NEEDS CLARIFICATION: retention period not specified]

### Privacy & Consent Requirements *(mandatory for features handling personal data)*

- **PC-001**: System MUST NOT store personal data unless user explicitly requests storage
- **PC-002**: Feature MUST NOT include advertising (monetizing mental health is prohibited)
- **PC-003**: Personal data MUST be stored locally on device in encrypted form
- **PC-004**: Network transmission MUST use encrypted channels (TLS 1.3+) OR data manually encrypted before transmission
- **PC-005**: Sensitive personal information MUST be password protected (business spec defines scope)
- **PC-006**: System MUST obtain clear, specific consent before collecting any personal information
- **PC-007**: Consent MUST include: purpose, duration, sharing details, and withdrawal method
- **PC-008**: Users MUST be able to view all stored data about themselves at any time
- **PC-010**: Users MUST be able to delete any or all data with immediate effect
- **PC-011**: Third-party data requires consent from all parties involved
- **PC-012**: If analytics used, MUST explicitly detail what's tracked, why, how it helps, AND allow user review before sending
- **PC-013**: **GATE: Sensitive personal information MUST NEVER be logged** (passwords, health data, identifiers)
- **PC-014**: If feature displays user data, provide data dashboard showing:
  - What data is stored
  - Where it's stored (local/cloud)
  - How long it will be retained
  - Who can access it

### Accessibility Requirements *(mandatory for all UI features)*

- **AX-001**: All interactive elements MUST have ≥44×44pt (iOS) / 48×48dp (Android) touch targets
- **AX-002**: System MUST support screen readers with semantic markup/native components
- **AX-003**: All functionality MUST be keyboard accessible with visible focus indicators
- **AX-004**: System MUST provide high contrast mode and respect system dark mode
- **AX-005**: Critical functions accessible within ≤2 taps/clicks (except therapeutic friction)
- **AX-006**: System MUST comply with WCAG 2.2 Level AA minimum
- **AX-007**: Content MUST use non-judgmental, affirming language (see Constitution I)

### Localization & Theming Requirements *(mandatory)*

- **LT-001**: All user-facing strings MUST be externalized for translation
- **LT-002**: System MUST support RTL (right-to-left) languages
- **LT-003**: System MUST format dates, times, numbers per user locale
- **LT-004**: Cultural sensitivity in examples, imagery, and metaphors
- **LT-005**: System MUST support user-customizable themes (colors, fonts, spacing)
- **LT-006**: System MUST provide dark mode support (reduces eye strain, supports sleep hygiene)
- **LT-007**: System MUST provide theme presets for accessibility needs:
  - High contrast mode
  - Dyslexia-friendly fonts
  - Reduced motion
- **LT-008**: User theme preferences MUST be stored locally by default
- **LT-009**: If feature supports personalization:
  - Respect user terminology preferences (save preferred terms)
  - Support adjustable content verbosity (brief/standard/detailed)
  - Support customizable notification tone and frequency

### Documentation & Help Requirements *(mandatory for all user-facing features)*

- **DH-001**: Feature MUST have clear, accessible documentation
- **DH-002**: Help buttons/icons MUST be visible (unless hidden in settings by user)
- **DH-003**: Contextual help MUST explain what feature does and how to use it
- **DH-004**: Use plain language, avoid jargon unless explained
- **DH-005**: Provide examples for complex interactions
- **DH-006**: If feature includes help system components:
  - Help icon/button MUST be consistently positioned across screens
  - Context-sensitive help MUST explain current screen/feature
  - Search functionality for help topics (if feature adds help content)
  - Onboarding tooltips for first-time users (dismissible)

### Error Resilience Requirements *(mandatory)*

- **ER-001**: Feature MUST handle all error cases gracefully (no crashes)
- **ER-002**: Input validation MUST occur at all boundaries
- **ER-003**: Error messages MUST be non-technical, supportive, and actionable
- **ER-004**: Feature MUST degrade gracefully when dependencies unavailable
- **ER-005**: **GATE: Sensitive personal information MUST NEVER be logged**

### Mobile-First Requirements *(mandatory)*

- **MF-001**: Design and test for mobile touch interfaces first (Android/iOS)
- **MF-002**: Feature MUST work on range of mobile screen sizes
- **MF-003**: Optimize for mobile constraints (battery, bandwidth, intermittent connectivity)
- **MF-004**: Support device rotation (portrait/landscape)
- **MF-005**: Respect system font size and accessibility settings
- **MF-006**: Notify users when internet/signal is poor or missing (don't blame the app)
- **MF-007**: No infinite spinners - provide clear status updates
- **MF-008**: Communicate efficiently to avoid delays at critical moments

### User Feedback Requirements *(include if feature involves user feedback/reporting)*

<!--
  CONSTITUTION REFERENCE: User feedback features support the development process
  but are not constitutional requirements. Include when feature involves:
  - Collecting user feedback on the feature
  - Bug reporting related to the feature
  - Feature requests or improvement suggestions
  - User support and communication
-->

- **UF-001**: Feedback channels MUST be easily accessible within feature (settings/help menu)
- **UF-002**: If feature includes feedback form, it MUST support:
  - Anonymous submission option
  - Optional contact information (never required)
  - Clear explanation of what data is collected
- **UF-003**: If feature includes bug reporting, it MUST support:
  - Optional screenshots/logs
  - Device/environment information (auto-collected if consented)
  - Privacy-safe error details (no sensitive data)
- **UF-004**: If feature includes feature requests, consider:
  - Voting/prioritization mechanism
  - Status visibility (planned, in progress, completed)
  - Credit system for implemented suggestions (with user permission)
- **UF-005**: Feedback acknowledgment MUST occur within 48 hours (can be automated)
- **UF-006**: Triage process MUST prioritize by: critical bugs, high-value features, nice-to-haves
- **UF-007**: Privacy requirements for feedback:
  - Never require personal information for submission
  - Make contact information optional
  - Allow anonymous feedback
  - Explain data collection clearly

### Key Entities *(include if feature involves data)*

- **[Entity 1]**: [What it represents, key attributes without implementation]
- **[Entity 2]**: [What it represents, relationships to other entities]

## Success Criteria *(mandatory)*

<!--
  ACTION REQUIRED: Define measurable success criteria.
  These must be technology-agnostic and measurable.
-->

### Measurable Outcomes

- **SC-001**: [Measurable metric, e.g., "Users can complete account creation in under 2 minutes"]
- **SC-002**: [Measurable metric, e.g., "System handles 1000 concurrent users without degradation"]
- **SC-003**: [User satisfaction metric, e.g., "90% of users successfully complete primary task on first attempt"]
- **SC-004**: [Business metric, e.g., "Reduce support tickets related to [X] by 50%"]
