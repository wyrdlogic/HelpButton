<!--
SYNC IMPACT REPORT
==================
Version Change: 1.5.0 → 1.6.0
Modified Principles:
  - Added: Opinionated Architecture section (MVVM, Repository, Abstraction-First, Clean Architecture)
  - Removed: User Feedback & Feature Requests section (moved to spec-template.md as feature requirements)
Rationale: Constitution should define HOW to build (architectural patterns, conventions) not WHAT to build
  (specific features like feedback forms). Architecture section establishes mandatory patterns for all code.
Templates Status:
  ✅ spec-template.md - Added User Feedback requirements section (UF-001 to UF-007)
  ⚠️ checklist-template.md - Consider adding architectural pattern checks
  ⚠️ plan-template.md - No changes required
  ⚠️ tasks-template.md - No changes required
Follow-up TODOs:
  - Review checklist for MVVM/Repository/Clean Architecture verification
-->

# HelpButton Constitution

## Core Principles

### I. Non-Judgmental Language & Inclusive Design (HIGHEST PRIORITY)

**All user-facing content MUST:**

- Use affirming, supportive language that validates user experiences
- Avoid terms that imply judgment, failure, or inadequacy (e.g., replace "failed to" with "unable to", "abandoned" with "paused", "ignored" with "not yet opened")
- Provide multiple ways to describe emotions and states (neurodiversity support)
- Never use medicalized language unless clinically appropriate and user-consented
- Default to person-first language while respecting identity-first preferences when known

**Design principles:**

- Support diverse cognitive styles (ADHD, autism spectrum, anxiety, depression patterns)
- Provide adjustable information density and cognitive load controls
- Offer multiple interaction patterns for the same functionality
- Never punish or highlight "inaction" - respect that rest is valid

**Rationale**: Mental health apps have unique power to harm through language. Non-judgmental communication is not optional—it is the foundation of psychological safety and must never be compromised for brevity or convention.

### II. Privacy First & Explicit Consent (NON-NEGOTIABLE)

**Data handling requirements:**

- Default to NOT storing any personal information unless user explicitly requests storage
- **NEVER include advertising** - monetizing mental health struggles is unethical and prohibited
- Personal information MUST be stored locally on device in encrypted form wherever feasible
- Network transmission: Data MUST be sent via encrypted channels (TLS 1.3+) OR manually encrypted by app using encryption best practices before transmission
- **Sensitive personal information MUST be password protected** - business spec determines scope (entire app or specific sections)
- Obtain clear, specific consent before ANY data collection with explanation of purpose, duration, and sharing
- Store ALL consent grants with timestamp, version, and exact text shown to user
- Implement right to withdraw consent at any time with immediate effect
- Maintain separate consent for each data category (mood logs, contacts, location, biometrics, etc.)

**Third-party data:**

- Require explicit consent from ALL parties before storing information about others (e.g., emergency contacts, support network)
- Provide mechanisms for third parties to request data deletion
- Never share identifiable information with third parties without explicit, informed consent

**Technical requirements:**

- Encrypt all personal data at rest and in transit
- Implement secure deletion (overwrite, not just mark deleted)
- Provide export functionality in standard formats (JSON, CSV)
- Regular security audits MUST be documented

**Rationale**: Mental health data is among the most sensitive personal information. Privacy violations can cause real harm, including discrimination, stigma, and loss of trust. Strong protections are ethical imperatives.

### III. Error Resilience & Robustness

**Reliability requirements:**

- App MUST be "bulletproof" - errors that reach users are unacceptable
- Comprehensive error handling at all layers (UI, business logic, data, network)
- Graceful degradation when features unavailable (offline mode, service disruptions)
- Never crash - catch and handle all exceptions appropriately
- User-facing error messages MUST be non-technical, supportive, and actionable

**Error prevention:**

- Input validation at all boundaries
- Type safety enforced (use strong typing where available)
- Defensive programming practices
- Guard clauses for preconditions
- Null/undefined checks where language requires

**Error recovery:**

- Retry logic for transient failures (network, etc.)
- Fallback options when primary path fails
- Clear recovery instructions for users
- Log errors for developer review (NO personal data in logs)
- **NEVER log sensitive personal information** (passwords, health data, personal identifiers, etc.)

**Rationale**: People in sensitive mental states cannot afford additional stress from app failures. An error or crash at a critical moment could cause real harm. Reliability is not optional - it is a moral imperative.

### IV. Mobile-First Design

**Platform priorities:**

1. **Primary**: Android smartphones and tablets, iOS smartphones and tablets
2. **Secondary**: Web browsers, Windows desktop

**Design implications:**

- Design and test for mobile touch interfaces first
- Optimize for mobile screen sizes and form factors
- Consider mobile-specific constraints (battery, bandwidth, intermittent connectivity)
- Touch targets sized for fingers, not mouse cursors
- Responsive layouts that adapt gracefully to desktop when needed

**Mobile-specific considerations:**

- Support device rotation (portrait/landscape)
- Respect system font size settings
- Work with mobile keyboards and input methods
- Support mobile OS features (notifications, widgets, share sheets)
- Minimize battery and data usage

**Network connectivity:**

- Notify users when internet access or phone signal is poor/missing
- Never show infinite spinners - provide clear status updates
- Communicate as efficiently as possible to avoid delays at critical moments
- Ensure app works with low bandwidth connections
- Differentiate between app issues and connectivity issues in user messaging

**Testing requirements:**

- Test on real mobile devices, not just emulators
- Test on range of screen sizes (small phone to large tablet)
- Test on older devices with limited resources
- Verify performance on mobile networks (4G, not just WiFi)

**Rationale**: Mental health support is needed wherever users are, and mobile devices are the primary computing platform for most people. Prioritizing mobile ensures the app works well where it's most needed.

### V. Zero-Friction Accessibility

**Interaction design:**

- Critical functions accessible in ≤2 taps/clicks (except where therapeutic friction is intentionally designed)
- No required account creation unless storage/sync requested by user
- Support offline functionality for core features
- Progressive enhancement: works with minimal device capabilities

**Accessibility standards:**

- WCAG 2.2 Level AA compliance MINIMUM
- Screen reader optimization with semantic HTML/native components
- High contrast mode support
- Keyboard navigation for all functionality
- Focus indicators clearly visible
- Touch targets ≥44×44pt (iOS) / 48×48dp (Android)

**Cognitive accessibility:**

- Clear visual hierarchy and consistent navigation
- Reduce decision fatigue through smart defaults and progressive disclosure
- Provide "escape hatches" from all flows
- Support customizable pacing (no forced timers except where therapeutically appropriate)

**Rationale**: Mental health challenges often include executive function difficulties, attention differences, and energy limitations. Friction is a barrier to help-seeking. Accessibility is not a feature—it is a requirement.

### VI. Transparency & User Control (NON-NEGOTIABLE)

**Data transparency principles:**

- Provide clear, accessible documentation of what data is stored, where, and for how long
- Explain in plain language how data is used, who can access it, and how it's protected
- Disclose any automated decision-making or pattern analysis with opt-out capability
- Users MUST be able to view all stored data about themselves
- Users MUST be able to delete any or all data at any time
- Users MUST be able to export data in portable formats

**Analytics transparency (when implemented):**

- MUST explicitly detail EXACTLY what is tracked (never personal information)
- MUST explain WHY each data point is tracked
- MUST describe how tracking benefits developers and/or users
- Example: "App crash reports (no personal data): Helps identify bugs to improve stability for all users"
- Users MUST be able to review all analytics data before it is sent
- Users MUST be able to opt out of all analytics tracking

**Anti-pattern prohibition:**

- No "dark patterns" that make privacy-protective choices harder

**Change notification:**

- Notify users of any changes to data practices before implementation
- Provide clear comparison of what changed
- Obtain renewed consent for material changes

**Rationale**: Trust is earned through transparency. Users managing mental health need agency and control—hidden processes undermine therapeutic relationships and user autonomy. Specific features implementing these principles are defined in individual specifications.

### VII. Code Documentation Standards

**Code documentation requirements:**

- Code comments MUST explain WHY, never HOW or WHAT (code should be self-documenting)
  - **STRICT**: Comments explaining implementation details indicate poor code clarity
  - Focus: Business rationale, non-obvious decisions, edge case reasoning, security considerations
  - Example: Good ✓ - "Validate before save to prevent race condition with concurrent updates" Bad ✗ - "Loop through array and check each item"
- Comments/documentation MUST NEVER reference issue numbers, user story IDs, or task identifiers
  - Code must stand alone without external tracking system context
  - Use descriptive commit messages and ADRs for traceability instead
- Architecture Decision Records (ADRs) for significant technical choices
- API documentation with examples
- Setup and contribution guides for maintainability

**User documentation principles:**

- User-facing features MUST have clear, accessible documentation
- Use plain language, avoid jargon unless explained
- Provide contextual help where users need it

**Rationale**: Good documentation is a development practice that ensures maintainability and team continuity. User-facing help features are defined in individual specifications.

### VIII. Internationalization & Personalization Principles

**Internationalization conventions:**

- All user-facing strings MUST be externalized for translation
- Cultural sensitivity in examples, imagery, and metaphors
- Locale-aware formatting conventions (dates, times, numbers, currencies)

**Personalization principles:**

- Support user customization where it improves accessibility or usability
- Store user preferences locally by default
- Respect user terminology preferences

**Rationale**: Mental health is deeply personal and culturally situated. Apps must be designed to support internationalization and personalization, with specific features defined in individual specifications.

### IX. AI-Agent Testing Workflow

**Development sequence (MANDATORY):**

1. **Design interfaces/abstractions**: Define contracts, interfaces, and API boundaries before implementation
2. **Design test cases**: Create comprehensive list of test scenarios based on business spec and interfaces (not code yet)
   - **GATE: Human MUST approve test scenarios from business logic perspective before proceeding**
   - This approval is about validating requirements understanding, NOT code review
3. **Write interfaces**: Implement the interface definitions and type contracts
4. **Write test code**: Implement tests based on human-approved scenarios
   - Tests may NEVER be updated or skipped without human approval of the proposed change
5. **Write implementation**: Implement the business logic and functionality
6. **Compile & validate**: Ensure code compiles with zero problems (including info-level issues) before testing
7. **Run tests & resolve failures**: Use decision tree below

**Test failure decision tree:**

When tests fail, determine the cause and follow the appropriate path:

- **6a. Business logic mismatch**: Test expectations differ from implementation behavior
  - Action: DO NOT update test → Update implementation to match test expectations
  - Rationale: Test represents approved business requirements

- **6b. Mock setup issue**: Test fails due to how mocks are configured
  - Ask: Does mock configuration conform to business logic requirements?
    - **Yes**: DO NOT update test → Update implementation to conform to test
    - **No**: Mock configuration is incorrect and unrelated to business logic → Present proposed change to human for approval

- **6c. Other failure reasons**: Test fails for reasons unrelated to business logic or mocks
  - Action: Explain failure to human with proposed solution → Await approval

**Repeat step 7 until all tests pass.**

**Test coverage expectations:**

- Privacy controls: 100% coverage (too critical to skip)
- Core functionality: ≥80% coverage
- UI components: accessibility + core interactions tested
- Error handling paths explicitly tested

**Testing philosophy:**

- Tests document approved business requirements and may not be changed without human approval
- Interface-first design enables clear contracts before implementation
- Human approval gate prevents AI agents from bypassing failing tests
- Failing tests block merges
- Flaky tests are treated as failures

**Rationale**: Mental health apps demand reliability. AI agents excel at interface design and implementation but struggle with TDD's rapid iteration. This workflow leverages AI strengths (design, implementation) while adding human oversight at the critical test approval gate (moved to design phase for business logic validation). The cost of bugs (lost trust, distress) is too high to allow test modification without human review.

### X. Framework Best Practices

**Technology choices:**

- Prefer mature, well-documented frameworks with strong accessibility support
- Follow official style guides and architectural patterns for chosen platform
- Use platform-native UI components where possible (better accessibility, performance, familiarity)
- Minimize dependencies; evaluate each for maintenance, security, bundle size

**Code quality:**

- **SOLID principles are MANDATORY**:
  - **S**ingle Responsibility: Each class/module has one reason to change
  - **O**pen/Closed: Open for extension, closed for modification
  - **L**iskov Substitution: Subtypes must be substitutable for base types
  - **I**nterface Segregation: Many specific interfaces better than one general
  - **D**ependency Inversion: Depend on abstractions, not concretions
- Idiomatic code following language/framework conventions
- Descriptive naming that reveals intent
- Comments explain WHY, not what (code should be self-documenting)
- Modular architecture with clear separation of concerns
- Avoid premature optimization (profile before optimizing)
- **Test code is first-class code**:
  - Same quality standards as production code (SOLID, naming, documentation)
  - Well-structured, maintainable, and readable
  - Refactor tests as rigorously as production code
  - Test code quality directly impacts system reliability

**Security practices:**

- Dependency scanning and timely updates
- Input validation and sanitization
- Secure credential storage (platform keychains, never plaintext)
- No secrets in code or version control

**Rationale**: Framework best practices exist for good reasons—they prevent bugs, improve maintainability, and leverage community knowledge. Deviations require explicit justification.

## Data Protection Standards

**Regulatory compliance:**

- GDPR compliance where applicable (EU users)
- CCPA compliance where applicable (California users)
- HIPAA awareness (not necessarily compliance unless handling PHI)
- Document compliance posture in privacy documentation

**Data minimization:**

- Collect only data necessary for explicit user-requested functionality
- Automatic data expiration policies (configurable by user, sensible defaults)
- Regular data cleanup (purge expired, orphaned data)
- No tracking for advertising or analytics without explicit opt-in

**Breach response:**

- Incident response plan documented and tested
- User notification within 72 hours of confirmed breach
- Transparent disclosure of what was compromised and remediation steps

## Development Model: Single Developer + AI Agents

**Team structure:**

- Primary: One human developer
- Supporting: AI agents for implementation, review, and analysis
- Developer reviews AI work; AI reviews developer work
- Human has final authority on all decisions

**Code review process:**

- **AI-generated code**: Developer reviews for correctness, constitution compliance, and quality
- **Developer-written code**: AI agents review for constitution compliance, best practices, potential issues
- Constitution compliance explicitly verified (use checklist template)
- Privacy/security changes require extra careful review
- Accessibility changes tested with assistive technology

**AI agent responsibilities:**

- Follow this constitution and specific instructions provided
- Flag potential constitution violations
- Suggest improvements for accessibility, security, performance
- Review for common errors and edge cases
- Generate tests according to approved test scenarios

**Quality gates:**

- All tests pass
- No new accessibility violations
- Security scan passes
- Privacy impact assessed for data-touching changes
- Zero compile/lint/info issues

**Documentation requirements:**

- User-facing changes documented in help text / user guide
- Data practices documented in privacy policy
- API changes documented with migration guide if breaking
- Architecture decisions recorded (ADRs) for significant choices

**Deployment:**

- Test thoroughly on real mobile devices before release
- Staged rollout for feature changes (beta testing)
- Ability to roll back within 5 minutes
- Monitoring for errors, performance, accessibility issues

## Opinionated Architecture

**Architectural patterns (MANDATORY):**

- **MVVM (Model-View-ViewModel)**: Separation of UI, presentation logic, and business logic
  - Views handle display only
  - ViewModels manage UI state and user interaction
  - Models represent business entities and rules
- **Repository Pattern**: Abstract data access behind well-defined interfaces
  - Single source of truth for data operations
  - Enables testing without real data sources
  - Supports multiple data sources (local, remote, cache)
- **Abstraction-First**: Define interfaces before implementations
  - Program to interfaces, not concrete classes
  - Enables dependency injection and testability
  - Supports multiple implementations (prod, test, mock)
- **Clean Architecture**: Organize code by dependency rules
  - Business logic independent of frameworks and UI
  - Inner layers know nothing about outer layers
  - Dependencies point inward toward business rules

**Dependency management:**

- Use dependency injection for all cross-cutting concerns
- Avoid static dependencies and singletons (except where platform requires)
- Make dependencies explicit through constructors/parameters
- Never hide dependencies through service locators

**Layer boundaries:**

- Clear separation between presentation, business logic, and data layers
- Each layer communicates through well-defined interfaces
- No circular dependencies between layers
- Data flows in one direction through layers

**Rationale**: These architectural patterns enforce the SOLID principles at a system level, improve testability, enable independent development of features, and ensure long-term maintainability. Consistent architecture reduces cognitive load and enables AI agents to navigate the codebase effectively.

## Governance

**Constitution authority:**

- This constitution supersedes project-level conventions and personal preferences
- Conflicts between constitution and external standards resolved in favor of stronger user protection
- Amendments require documented justification and version increment

**Amendment process:**

- Document proposed changes with rationale
- Assess impact on existing features and planned work
- Update version according to semantic versioning:
  - MAJOR: Removing or fundamentally changing a principle
  - MINOR: Adding new principle or section
  - PATCH: Clarifications, typo fixes, non-semantic refinements
- Update dependent templates and documentation
- Consider user feedback in amendment decisions

**Compliance enforcement:**

- Developer and AI agents verify principle adherence in all reviews
- Automated checks where possible (accessibility, security scans, test coverage)
- Regular constitution review (quarterly)
- User feedback directly informs principle evolution

**Exception handling:**

- Violations require explicit justification and documented approval
- Temporary exceptions include remediation timeline
- Repeated exceptions trigger constitution amendment discussion

**Guidance reference:**

- Runtime development guidance for AI agents located in `.github/agents/` and `.github/prompts/`
- Agent-specific guidance may reference but must not contradict this constitution

**Version**: 1.6.0 | **Ratified**: 2025-12-15 | **Last Amended**: 2025-12-15
