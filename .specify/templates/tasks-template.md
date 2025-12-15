---

description: "Task list template for feature implementation"
---

# Tasks: [FEATURE NAME]

**Input**: Design documents from `/specs/[###-feature-name]/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: The examples below include test tasks. Tests are OPTIONAL - only include them if explicitly requested in the feature specification.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Single project**: `src/`, `tests/` at repository root
- **Web app**: `backend/src/`, `frontend/src/`
- **Mobile**: `api/src/`, `ios/src/` or `android/src/`
- Paths shown below assume single project - adjust based on plan.md structure

<!-- 
  ============================================================================
  IMPORTANT: The tasks below are SAMPLE TASKS for illustration purposes only.
  
  The /speckit.tasks command MUST replace these with actual tasks based on:
  - User stories from spec.md (with their priorities P1, P2, P3...)
  - Feature requirements from plan.md
  - Entities from data-model.md
  - Endpoints from contracts/
  
  Tasks MUST be organized by user story so each story can be:
  - Implemented independently
  - Tested independently
  - Delivered as an MVP increment
  
  DO NOT keep these sample tasks in the generated tasks.md file.
  ============================================================================
-->

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create project structure per implementation plan
- [ ] T002 Initialize [language] project with [framework] dependencies
- [ ] T003 [P] Configure linting and formatting tools

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

Examples of foundational tasks (adjust based on your project):

- [ ] T004 Setup data persistence layer (if needed)
- [ ] T005 [P] Implement authentication/authorization framework (if needed)
- [ ] T006 [P] Setup routing and navigation structure
- [ ] T007 Create base models/entities that all stories depend on
- [ ] T008 Configure comprehensive error handling and logging infrastructure (no personal data in logs)
- [ ] T009 Setup environment configuration management
- [ ] T010 [P] Implement local encrypted storage for personal data
- [ ] T011 [P] Ensure all network communication uses TLS 1.3+ only
- [ ] T012 [P] Setup localization framework (i18n) and externalize strings
- [ ] T013 [P] Implement theme system with dark mode support
- [ ] T014 [P] Setup accessibility testing framework and WCAG validation
- [ ] T015 Implement consent management system with versioning
- [ ] T016 Implement password protection system for sensitive information
- [ ] T017 Create data viewing/deletion/export infrastructure
- [ ] T018 [P] Configure offline support / local storage strategy
- [ ] T019 [P] Configure mobile-first UI framework for Android/iOS
- [ ] T020 [P] Implement network connectivity detection and user notification
- [ ] T021 [P] Setup MVVM architecture (Models, Views, ViewModels)
- [ ] T022 [P] Implement Repository pattern for data access abstraction
- [ ] T023 [P] Configure dependency injection framework
- [ ] T024 [P] Establish Clean Architecture layer boundaries (presentation/business/data)

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - [Title] (Priority: P1) 🎯 MVP

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 1 (OPTIONAL - only if tests requested) ⚠️

> **AI-Agent Testing Workflow (Constitution VII):**
>
> 1. Design interfaces/abstractions
> 2. Design test scenarios based on business spec (list scenarios, not code)
> 3. **HUMAN APPROVAL GATE** - Present test scenarios for approval (business logic perspective)
> 4. Write interfaces/contracts
> 5. Implement test code based on approved scenarios
> 6. Implement business logic
> 7. Ensure zero compile/lint/info issues
> 8. Run tests and resolve failures per decision tree (tests may NOT be modified without approval)

- [ ] T025 [P] [US1] Design interfaces/abstractions for [feature]
- [ ] T026 [P] [US1] Design test scenarios for [feature] (document expected behaviors)
- [ ] T027 [US1] **GATE: Human approval of test scenarios required (business logic validation)**
- [ ] T028 [P] [US1] Write interfaces/contracts in [appropriate location]
- [ ] T029 [P] [US1] Implement test code based on approved scenarios (first-class code quality)
- [ ] T030 [P] [US1] Contract tests for [endpoints/interfaces]
- [ ] T031 [P] [US1] Integration tests for [user journeys]

### Implementation for User Story 1

- [ ] T032 [P] [US1] Create [Entity1] model/class (SOLID principles)
- [ ] T033 [P] [US1] Create [Entity2] model/class (SOLID principles)
- [ ] T034 [P] [US1] Implement Repository for [Entity] (abstraction-first)
- [ ] T035 [P] [US1] Implement ViewModel for [Feature] (MVVM pattern)
- [ ] T036 [US1] Implement [Service/Controller] following Clean Architecture
- [ ] T037 [US1] Implement [feature/endpoint] with dependency injection
- [ ] T038 [US1] Add input validation and error handling
- [ ] T039 [US1] Add code comments explaining WHY (business rationale, non-obvious decisions)
- [ ] T040 [US1] **GATE: Verify NO issue numbers or task IDs in code/comments**
- [ ] T041 [US1] **GATE: Ensure zero compile/lint/info issues**
- [ ] T042 [US1] Run tests and resolve failures (tests may NOT be modified without approval)

### Privacy & Consent for User Story 1 (if handles personal data)

- [ ] T043 [US1] Verify NO advertising included in feature
- [ ] T044 [US1] Implement local encrypted storage for personal data
- [ ] T045 [US1] Ensure network transmission uses TLS 1.3+ OR manual encryption before sending
- [ ] T046 [US1] Implement password protection for sensitive information (per business spec scope)
- [ ] T047 [US1] Implement consent dialog with clear purpose/duration/sharing explanation
- [ ] T048 [US1] Store consent record with timestamp and version
- [ ] T049 [US1] Implement data viewing capability for user's own data
- [ ] T050 [US1] Implement data export in portable formats (JSON, CSV)
- [ ] T051 [US1] Implement secure deletion with immediate effect
- [ ] T052 [US1] Add consent withdrawal mechanism
- [ ] T053 [US1] If analytics used, allow user to review data before sending and explain what/why/benefit
- [ ] T054 [US1] **GATE: Verify sensitive personal information is NEVER logged**

### Accessibility for User Story 1 (all UI features)

- [ ] T055 [P] [US1] Review all text for non-judgmental language (Constitution I)
- [ ] T056 [P] [US1] Ensure touch targets ≥44×44pt / 48×48dp
- [ ] T057 [P] [US1] Add screen reader labels and semantic markup
- [ ] T058 [P] [US1] Implement keyboard navigation with focus indicators
- [ ] T059 [P] [US1] Test with high contrast mode and dark theme
- [ ] T060 [P] [US1] Verify critical functions accessible within ≤2 taps
- [ ] T061 [US1] Run automated WCAG 2.2 AA compliance check

### Localization & Theming for User Story 1

- [ ] T062 [P] [US1] Externalize all user-facing strings to locale files
- [ ] T063 [P] [US1] Test UI with RTL language
- [ ] T064 [P] [US1] Apply theme system to all UI components
- [ ] T065 [P] [US1] Verify locale-aware date/time/number formatting

### Error Resilience for User Story 1

- [ ] T066 [P] [US1] Implement comprehensive error handling (no crashes)
- [ ] T067 [P] [US1] Add input validation at all boundaries
- [ ] T068 [P] [US1] Create supportive, actionable error messages
- [ ] T069 [P] [US1] Implement graceful degradation for offline/errors
- [ ] T070 [US1] **GATE: Verify NO sensitive personal information is logged anywhere**

### Mobile-First for User Story 1

- [ ] T071 [P] [US1] Design for mobile touch interfaces (Android/iOS primary)
- [ ] T072 [P] [US1] Test on range of mobile screen sizes
- [ ] T073 [P] [US1] Verify portrait/landscape rotation support
- [ ] T074 [P] [US1] Optimize for mobile constraints (battery, bandwidth)
- [ ] T075 [P] [US1] Implement network connectivity detection and user notifications
- [ ] T076 [P] [US1] Replace infinite spinners with clear status updates
- [ ] T077 [P] [US1] Optimize communication efficiency for low bandwidth
- [ ] T078 [US1] Test on real mobile devices (not just emulators)

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - [Title] (Priority: P2)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 2 (OPTIONAL - only if tests requested) ⚠️

- [ ] T018 [P] [US2] Contract test for [endpoint] in tests/contract/test_[name].py
- [ ] T019 [P] [US2] Integration test for [user journey] in tests/integration/test_[name].py

### Implementation for User Story 2

- [ ] T020 [P] [US2] Create [Entity] model in src/models/[entity].py
- [ ] T021 [US2] Implement [Service] in src/services/[service].py
- [ ] T022 [US2] Implement [endpoint/feature] in src/[location]/[file].py
- [ ] T023 [US2] Integrate with User Story 1 components (if needed)

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - [Title] (Priority: P3)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 3 (OPTIONAL - only if tests requested) ⚠️

- [ ] T024 [P] [US3] Contract test for [endpoint] in tests/contract/test_[name].py
- [ ] T025 [P] [US3] Integration test for [user journey] in tests/integration/test_[name].py

### Implementation for User Story 3

- [ ] T026 [P] [US3] Create [Entity] model in src/models/[entity].py
- [ ] T027 [US3] Implement [Service] in src/services/[service].py
- [ ] T028 [US3] Implement [endpoint/feature] in src/[location]/[file].py

**Checkpoint**: All user stories should now be independently functional

---

[Add more user story phases as needed, following the same pattern]

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] TXXX [P] Documentation updates in docs/
- [ ] TXXX Code cleanup and refactoring
- [ ] TXXX Performance optimization across all stories
- [ ] TXXX [P] Additional unit tests (if requested) in tests/unit/
- [ ] TXXX Security hardening
- [ ] TXXX Run quickstart.md validation

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - May integrate with US1/US2 but should be independently testable

### Within Each User Story

- Tests (if included) MUST be written and FAIL before implementation
- Models before services
- Services before endpoints
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel
- Models within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together (if tests requested):
Task: "Contract test for [endpoint] in tests/contract/test_[name].py"
Task: "Integration test for [user journey] in tests/integration/test_[name].py"

# Launch all models for User Story 1 together:
Task: "Create [Entity1] model in src/models/[entity1].py"
Task: "Create [Entity2] model in src/models/[entity2].py"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
   - Developer C: User Story 3
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence
