# Tasks: Remote CLI Control via Mobile (CodeSwipe MVP)

**Input**: Design documents from `/specs/1-remote-cli/`
**Feature**: Remote CLI Control via Mobile
**Feature Branch**: 1-remote-cli

**Tests**: Tests are OPTIONAL for this feature - not explicitly requested in specification.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

-  **[P]**  : Can run in parallel (different files, no dependencies)
-  **[Story]**  : Which user story this task belongs to (US1, US2, US3, US4)
- Include exact file paths in descriptions

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and dual-project structure setup

- [ ] T001 Create host-agent/ directory structure per plan.md
- [ ] T002 Initialize Python project with Poetry (pyproject.toml) in host-agent/
- [ ] T003 Create mobile-client/ directory structure per plan.md
- [ ] T004 Initialize Flutter project (pubspec.yaml) in mobile-client/
- [ ] T005 [P] Add Git .gitignore files for both Python and Flutter projects
- [ ] T006 [P] Create shared protocol/ directory for WebSocket message schemas

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core WebSocket protocol and PTY wrapper that MUST be complete before user stories

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

### Host Agent Foundational Components

- [ ] T007 Create Session model in host-agent/src/codeswipe/models/session.py
- [ ] T008 Create DecisionCard model in host-agent/src/codeswipe/models/decision_card.py
- [ ] T009 Create Message protocol classes in host-agent/src/codeswipe/models/message.py
- [ ] T010 Implement PTY wrapper (pexpect) in host-agent/src/codeswipe/pty_wrapper.py
- [ ] T011 Implement WebSocket server (asyncio) in host-agent/src/codeswipe/websocket_server.py
- [ ] T012 Implement prompt detection (regex patterns) in host-agent/src/codeswipe/prompt_detector.py
- [ ] T013 Implement session manager in host-agent/src/codeswipe/session_manager.py
- [ ] T014 Implement QR code generator in host-agent/src/codeswipe/qr_generator.py
- [ ] T015 Implement state machine (passthrough/interception) in host-agent/src/codeswipe/state_machine.py
- [ ] T016 Implement CLI entry point in host-agent/src/codeswipe/cli.py

### Mobile Client Foundational Components

- [ ] T017 Create Session model in mobile-client/lib/models/session.dart
- [ ] T018 Create DecisionCard model in mobile-client/lib/models/decision_card.dart
- [ ] T019 Create WebSocketMessage model in mobile-client/lib/models/web_socket_message.dart
- [ ] T020 Implement WebSocket service in mobile-client/lib/services/web_socket_service.dart
- [ ] T021 Implement session manager in mobile-client/lib/services/session_manager.dart
- [ ] T022 Implement gesture handler in mobile-client/lib/services/gesture_handler.dart
- [ ] T023 Create card stack provider in mobile-client/lib/providers/card_stack_provider.dart
- [ ] T024 Create colors utility in mobile-client/lib/utils/colors.dart
- [ ] T025 Create constants in mobile-client/lib/utils/constants.dart

**Checkpoint**: WebSocket protocol, PTY wrapper, and core models ready. User story implementation can now begin.

---

## Phase 3: User Story 1 - Execute CLI Decision Remotely (Priority: P1) 🎯 MVP

**Goal**: Enable remote execution of Claude Code decisions via mobile swipe gestures

**Independent Test**: Run a mock script with 1/2/3 prompts on host while connected from mobile. Swipe right should send "1\n" to subprocess and execution continues.

### Mobile UI Components

- [ ] T026 [P] [US1] Create main_screen.dart with status bar in mobile-client/lib/screens/
- [ ] T027 [P] [US1] Create detail_screen.dart in mobile-client/lib/screens/
- [ ] T028 [P] [US1] Implement DecisionCard widget in mobile-client/lib/widgets/decision_card.dart
- [ ] T029 [P] [US1] Implement StatusBar widget in mobile-client/lib/widgets/status_bar.dart

### Host Agent Implementation

- [ ] T030 [US1] Implement swipe_right handler (send "1\n" to PTY) in host-agent/src/codeswipe/session_manager.py
- [ ] T031 [US1] Implement NEW_CARD message generation in host-agent/src/codeswipe/websocket_server.py
- [ ] T032 [US1] Implement STATUS_UPDATE broadcast in host-agent/src/codeswipe/session_manager.py
- [ ] T033 [US1] Implement SWIPE_ACTION handler for swipe_right in host-agent/src/codeswipe/websocket_server.py

### Mobile Implementation

- [ ] T034 [US1] Connect swipe_right gesture to WebSocket send in mobile-client/lib/services/gesture_handler.dart
- [ ] T035 [US1] Implement SWIPE_ACTION message sender in mobile-client/lib/services/web_socket_service.dart
- [ ] T036 [US1] Update card status to processed on swipe_right in mobile-client/lib/providers/card_stack_provider.dart
- [ ] T037 [US1] Add card animation for swipe_right in mobile-client/lib/widgets/decision_card.dart

**Checkpoint**: User Story 1 complete - can remotely execute option 1 via swipe right gesture

---

## Phase 4: User Story 2 - Remember Decision for Future Automation (Priority: P2)

**Goal**: Enable long-press swipe right gesture to send option 2 (Claude Code remembers decision)

**Independent Test**: Run mock script with similar prompts twice. First run: long-press swipe right (option 2). Second run: verify Claude Code auto-proceeds without generating card.

### Host Agent Implementation

- [ ] T038 [US2] Implement long_press_swipe_right handler (send "2\n" to PTY) in host-agent/src/codeswipe/session_manager.py
- [ ] T039 [US2] Add long-press detection logic in host-agent/src/codeswipe/websocket_server.py SWIPE_ACTION handler

### Mobile Implementation

- [ ] T040 [US2] Implement long-press gesture detection in mobile-client/lib/services/gesture_handler.dart
- [ ] T041 [US2] Implement long-press + swipe_right combo gesture in mobile-client/lib/widgets/decision_card.dart
- [ ] T042 [US2] Add visual indicator for long-press state in mobile-client/lib/widgets/decision_card.dart
- [ ] T043 [US2] Connect long_press_swipe_right to WebSocket send in mobile-client/lib/services/gesture_handler.dart
- [ ] T044 [US2] Update card status to processed on long_press_swipe_right in mobile-client/lib/providers/card_stack_provider.dart

**Checkpoint**: User Story 2 complete - can send option 2 via long-press swipe right

---

## Phase 5: User Story 3 - Skip Operation and View Session Status (Priority: P3)

**Goal**: Enable swipe left to skip operations (option 3) and display session status information

**Independent Test**: Run mock script with optional operations, swipe left to skip. Verify operation is skipped and next operation proceeds. Status bar displays active/total counts and connection status.

### Host Agent Implementation

- [ ] T045 [US3] Implement swipe_left handler (send "3\n" to PTY) in host-agent/src/codeswipe/session_manager.py
- [ ] T046 [US3] Add swipe_left to SWIPE_ACTION handler in host-agent/src/codeswipe/websocket_server.py

### Mobile Implementation

- [ ] T047 [US3] Implement swipe_left gesture in mobile-client/lib/services/gesture_handler.dart
- [ ] T048 [US3] Connect swipe_left to WebSocket send in mobile-client/lib/services/web_socket_service.dart
- [ ] T049 [US3] Update card status to processed on swipe_left in mobile-client/lib/providers/card_stack_provider.dart
- [ ] T050 [US3] Update status bar to show connection status in mobile-client/lib/widgets/status_bar.dart
- [ ] T051 [US3] Update status bar to show session duration in mobile-client/lib/widgets/status_bar.dart
- [ ] T052 [US3] Update status bar to show active/total card counts in mobile-client/lib/widgets/status_bar.dart
- [ ] T053 [US3] Add environment badge (color-coded) in mobile-client/lib/widgets/status_bar.dart
- [ ] T054 [US3] Add card animation for swipe_left in mobile-client/lib/widgets/decision_card.dart

**Checkpoint**: User Story 3 complete - can skip operations and view session status

---

## Phase 6: User Story 4 - Temporarily Archive Card and View Session Stats (Priority: P3)

**Goal**: Enable swipe up to archive cards temporarily and view archived cards in 2x2 grid

**Independent Test**: Create multiple cards, swipe up to archive some. Verify they disappear from active stack but appear in archived view. Status bar shows correct active/total counts.

### Host Agent Implementation

- [ ] T055 [US4] Implement swipe_up handler (archive card, no PTY input) in host-agent/src/codeswipe/session_manager.py
- [ ] T056 [US4] Add swipe_up to SWIPE_ACTION handler in host-agent/src/codeswipe/websocket_server.py
- [ ] T057 [US4] Implement card archiving logic in host-agent/src/codeswipe/session_manager.py

### Mobile Implementation

- [ ] T058 [US4] Implement swipe_up gesture in mobile-client/lib/services/gesture_handler.dart
- [ ] T059 [US4] Connect swipe_up to WebSocket send in mobile-client/lib/services/web_socket_service.dart
- [ ] T060 [US4] Update card status to archived on swipe_up in mobile-client/lib/providers/card_stack_provider.dart
- [ ] T061 [US4] Create archived_screen.dart in mobile-client/lib/screens/
- [ ] T062 [US4] Create small_decision_card widget in mobile-client/lib/widgets/small_decision_card.dart
- [ ] T063 [US4] Create archived_grid widget (2x2 layout) in mobile-client/lib/widgets/archived_grid.dart
- [ ] T064 [US4] Add card animation for swipe_up in mobile-client/lib/widgets/decision_card.dart
- [ ] T065 [US4] Implement navigation to archived view in mobile-client/lib/screens/main_screen.dart
- [ ] T066 [US4] Implement unarchive functionality in mobile-client/lib/providers/card_stack_provider.dart

**Checkpoint**: User Story 4 complete - can archive cards and view archived cards in grid

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect all user stories

### Host Agent Polish

- [ ] T067 [P] Implement config file loading (~/.codeswipe/config.json) in host-agent/src/codeswipe/config.py
- [ ] T068 [P] Implement automatic port increment if occupied in host-agent/src/codeswipe/websocket_server.py
- [ ] T069 [P] Add comprehensive logging throughout host-agent/
- [ ] T070 [P] Implement graceful shutdown handler in host-agent/src/codeswipe/cli.py
- [ ] T071 Implement PTY fallback on disconnect in host-agent/src/codeswipe/state_machine.py
- [ ] T072 Implement heartbeat mechanism in host-agent/src/codeswipe/websocket_server.py
- [ ] T073 Implement reconnection with exponential backoff in host-agent/src/codeswipe/websocket_server.py
- [ ] T074 Add error handling and validation throughout host-agent/src/codeswipe/

### Mobile Client Polish

- [ ] T075 [P] Implement WebSocket reconnection with exponential backoff in mobile-client/lib/services/web_socket_service.dart
- [ ] T076 [P] Implement heartbeat mechanism in mobile-client/lib/services/web_socket_service.dart
- [ ] T077 [P] Add dark mode UI theming in mobile-client/lib/main.dart
- [ ] T078 [P] Add terminal-like aesthetics in mobile-client/lib/utils/constants.dart
- [ ] T079 [P] Add error handling and user-friendly error messages in mobile-client/lib/services/
- [ ] T080 [P] Add loading states and connectivity indicators in mobile-client/lib/widgets/
- [ ] T081 Implement session color generation (HSL algorithm) in mobile-client/lib/utils/colors.dart
- [ ] T082 Add gesture feedback (haptic/vibration) in mobile-client/lib/services/gesture_handler.dart

### Cross-Cutting Concerns

- [ ] T083 [P] Update and verify quickstart.md matches implementation
- [ ] T084 [P] Add README.md for host-agent/
- [ ] T085 [P] Add README.md for mobile-client/
- [ ] T086 [P] Create integration test script based on quickstart.md scenarios
- [ ] T087 Update project documentation

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
  - Must complete entities, WebSocket server, PTY wrapper, session manager
- **User Stories (Phase 3-6)**: All depend on Foundational phase completion
  - US1 (P1) → US2 (P2) → US3 (P3) → US4 (P3)
  - Or in parallel if different developers work on each story
- **Polish (Phase 7)**: Depends on all desired user stories being complete

### User Story Dependencies

- **US1 (P1)**: Can start after Phase 2 - No dependencies on other stories
- **US2 (P2)**: Can start after Phase 2 - Depends on US1 swipe_right gesture detection pattern
- **US3 (P3)**: Can start after Phase 2 - Depends on US1 swipe gesture pattern
- **US4 (P3)**: Can start after Phase 2 - Depends on US1 swipe gesture pattern

### Within Each User Story

- Host agent and mobile can be developed in parallel
- Models before services/endpoints
- Core gesture implementation before UI polish
- Story complete before moving to next priority

### Parallel Opportunities

**Phase 1 (Setup)**:
- T001, T002, T003, T004, T005, T006 can all run in parallel

**Phase 2 (Foundational)**:
- Host agent models (T007, T008, T009) can run in parallel
- Mobile models (T017, T018, T019) can run in parallel
- Host services (T010, T011, T012, T013, T014, T015) can run in parallel after models
- Mobile services (T020, T021, T022) can run in parallel after models
- UI providers/widgets (T023, T024, T025) can run in parallel

**Within User Stories**:
- Host and mobile implementations can run in parallel
- UI components (T026, T027, T028, T029) can run in parallel
- Multiple gesture handlers (US2, US3, US4) can be developed in parallel after US1 pattern established

**Polish Phase**:
- All tasks marked [P] can run in parallel
- Host polish (T067-T074) can run parallel to mobile polish (T075-T082)

---

## Parallel Example: User Story 1 Implementation

```bash
# Host agent team:
Task: "Implement swipe_right handler (send '1\\n' to PTY) in host-agent/src/codeswipe/session_manager.py"
Task: "Implement NEW_CARD message generation in host-agent/src/codeswipe/websocket_server.py"
Task: "Implement SWIPE_ACTION handler for swipe_right in host-agent/src/codeswipe/websocket_server.py"

# Mobile team (parallel):
Task: "Create main_screen.dart with status bar in mobile-client/lib/screens/"
Task: "Create DecisionCard widget in mobile-client/lib/widgets/decision_card.dart"
Task: "Connect swipe_right gesture to WebSocket send in mobile-client/lib/services/gesture_handler.dart"

# These teams work independently and integrate at the end
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test US1 independently
   - Run mock script with 1/2/3 prompts
   - Connect mobile app
   - Swipe right to execute option 1
   - Verify PTY receives "1\n" and execution continues
5. Deploy/demo if ready
6. Success criteria:
   - Prompt detection <100ms
   - Mobile notification <500ms
   - Swipe gesture recognized and sends correct option

### Incremental Delivery

1. **Phase 1+2**: Setup + Foundational → Foundation ready (T001-T025)
2. **Phase 3**: Add US1 → Test independently → Deploy/Demo (MVP!)
3. **Phase 4**: Add US2 → Test independently → Deploy/Demo
4. **Phase 5**: Add US3 → Test independently → Deploy/Demo
5. **Phase 6**: Add US4 → Test independently → Deploy/Demo
6. Each story adds value without breaking previous stories

### Parallel Team Strategy

With 4 developers:

1. **Dev A**: Host agent foundational (T007-T016)
2. **Dev B**: Mobile client foundational (T017-T025)
3. **Dev C**: US1-2 mobile implementation (T026-T029, T040-T044)
4. **Dev D**: US3-4 mobile implementation (T047-T066)

After Phase 2 complete:
- All devs work on user stories in parallel
- Integrate frequently (daily)
- Test each story independently before merge

---

## Success Criteria Verification

**SC-001 (Mobile notification <5s)**:
- Test T031: Measure time from Claude Code prompt to NEW_CARD message sent
- Test T034: Measure time from NEW_CARD to mobile notification displayed
- Target: <5 seconds total

**SC-002 (95% first-attempt success)**:
- Test T030/T038/T045/T055: Verify gesture recognition accuracy
- Test T033/T039/T046/T056: Verify correct option sent to PTY
- Target: 95% of gestures correctly recognized and processed

**SC-003 (<2% disconnect rate)**:
- Test T072/T076: Monitor WebSocket connection stability
- Test over 100 sessions: Count disconnections
- Target: <2 disconnects per 100 sessions

**SC-004 (Fallback <1s on disconnect)**:
- Test T071: Simulate disconnect, measure fallback to manual mode time
- Target: <1 second

**SC-005 (<500ms card display)**:
- Test T031: Measure from prompt detection to NEW_CARD message
- Test T034/T038/T045/T055: Measure message processing to UI update
- Target: <500ms total

**SC-006 (10+ cards without degradation)**:
- Test all user stories: Create 10+ pending cards
- Verify: UI remains responsive, gestures work correctly
- Target: No performance issues

**SC-007 (Archived cards persist)**:
- Test T055/T060: Archive cards, close app, reconnect
- Verify: Archived cards still accessible
- Target: Cards persist until explicitly processed

**SC-008 (98% prompt detection accuracy)**:
- Test T011/T012: Run Claude Code with various prompts
- Count: Correct detections / total prompts
- Target: ≥98% accuracy
