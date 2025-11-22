# Feature Specification: Remote CLI Control via Mobile (CodeSwipe MVP)

**Feature Branch**: `[1-remote-cli]`
**Created**: 2025-11-21
**Status**: Draft
**Input**: User description: "Build a developer tool called CodeSwipe ("Your Pocket CTO"). It allows developers to approve/reject CLI prompts remotely via a mobile app using a Tinder-like card interface. System Components: PC Host Agent (CLI Wrapper) that wraps a target command (specifically optimized for claude CLI), uses PTY to intercept stdout for prompt detection and write to stdin for user actions, serves a WebSocket server for the mobile client, generates a QR code/Token for pairing. If disconnected, it falls back to standard terminal passthrough. Mobile Client App displays CLI output prompts as cards with gestures: Swipe Right -> Send option 1, Long-press Swipe Right -> Send option 2 (remember choice), Swipe Left -> Send option 3 (skip/cancel). Core Workflow: User runs codeswipe on PC hosting Claude Code, scans QR code with mobile app, PC detects a prompt (Claude Code presents options 1,2,3), Mobile shows a card, User swipes, PC injects selected option via stdin."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Execute CLI Decision Remotely (Priority: P1) 🎯 MVP

A developer is away from their desk when Claude Code pauses with a prompt (e.g., "Check Python syntax? Options: 1. Run check, 2. Always run check, 3. Skip"). They receive a notification on their mobile phone, open CodeSwipe, see a decision card showing the action details, swipe right to select option 1, and the check runs automatically on their PC.

**Why this priority**: This is the core value proposition - enabling remote execution of CLI decisions without being physically at the computer. Without this, the product has no unique value.

**Independent Test**: Can be tested by running a script that presents Claude Code-style prompts (options 1/2/3) on the host PC while connecting from a mobile device. The test passes if swiping right on the mobile app sends "1\n" to the subprocess and execution continues.

**Acceptance Scenarios**:

1. **Given** Claude Code is running and presents options "1. Run syntax check, 2. Always run checks, 3. Skip"
   **When** the developer swipes right on the decision card
   **Then** the host agent sends "1\n" to the PTY subprocess and the check runs

2. **Given** the mobile app is connected to the host agent
   **When** a new prompt appears with multiple options
   **Then** the mobile app receives and displays a new decision card within 500ms

3. **Given** a decision card is displayed with title "Run test suite?"
   **When** the user taps the card
   **Then** detailed information (full command, impact) is displayed

---

### User Story 2 - Remember Decision for Future Automation (Priority: P2)

A developer sees a recurring prompt (e.g., "Run syntax check?") and wants to automate this decision for future sessions. They long-press swipe right on the card to select option 2, which tells Claude Code to remember this choice. Next time a similar check is needed, Claude Code automatically runs it without prompting.

**Why this priority**: This leverages Claude Code's built-in memory feature (option 2), creating a "set and forget" experience for routine decisions. Reduces cognitive load for developers and demonstrates intelligent automation.

**Independent Test**: Test by running a script twice with similar prompts. On first run, long-press swipe right (option 2). On second run, verify Claude Code automatically proceeds without generating a card. Can be tested independently from remote connectivity features.

**Acceptance Scenarios**:

1. **Given** a prompt "Run syntax check? Options: 1. Run, 2. Always run, 3. Skip"
   **When** the user long-presses and swipes right (selecting option 2)
   **Then** the system sends "2\n" to the subprocess and Claude Code remembers the choice

2. **Given** Claude Code has remembered a decision from a previous session
   **When** a similar operation occurs later
   **Then** Claude Code automatically executes it without generating a mobile card

3. **Given** the mobile app receives a card from Claude Code
   **When** the front surface displays the operation details
   **Then** it shows the operation title, decision type, and affected files/functions

---

### User Story 3 - Skip Operation and View Session Status (Priority: P3)

A developer sees a prompt but decides not to run the operation (e.g., "Run expensive integration tests?"). They swipe left on the card to select option 3, skipping the operation. They can view the status bar at the top of the screen to see connection status, session duration, and environment badges.

**Why this priority**: Important for selective execution of operations, but not essential for core MVP. Provides flexibility in workflow control and basic session monitoring.

**Independent Test**: Can be tested by running a script with optional operations and swiping left. Verify the operation is skipped and next operation proceeds. Status bar updates independently.

**Acceptance Scenarios**:

1. **Given** a prompt "Run integration tests? Options: 1. Run, 2. Always run, 3. Skip"
   **When** the user swipes left (selecting option 3)
   **Then** the system sends "3\n" to skip and execution continues with next operation

2. **Given** multiple decision cards in the 3D stack
   **When** the user processes the top card (swipes right/left)
   **Then** that card moves to the bottom of the stack and the next card becomes active

3. **Given** the mobile app is connected to a host running in production environment
   **When** the user views the status bar at the top of the screen
   **Then** they see: connection status (connected/disconnected), session duration, and color-coded environment badge (red for production, blue for local, etc.)

---

### User Story 4 - Temporarily Archive Card and View Session Stats (Priority: P3)

A developer sees a decision card but is not ready to process it yet. They swipe up on the card to archive it temporarily, which removes it from the active stack but keeps it accessible. They can view the status bar at the top of the screen showing active card count and total card count (e.g., "Active: 2, Total: 5"). Later, they can tap to view archived cards and process them.

**Why this priority**: Important for managing large numbers of pending decisions and prioritizing urgent items. Provides workflow flexibility without losing track of less critical decisions. Provides workflow flexibility without losing track of less critical decisions. Not essential for core MVP but valuable for power users.

**Independent Test**: Can be tested by creating multiple decision cards and swiping up to archive some. Verify they disappear from active stack but appear in archived view. Status bar updates correctly to show active/total counts.

**Acceptance Scenarios**:

1. **Given** a decision card "Run integration tests" is displayed
   **When** the user swipes up on the card
   **Then** the card is archived (removed from active stack but accessible via archived view)

2. **Given** 5 decision cards exist with 3 active and 2 archived
   **When** the user views the status bar at the top of the screen
   **Then** they see "Active: 3, Total: 5" indicating current active cards and total cards

3. **Given** some cards have been archived via swipe up gesture
   **When** the user taps a dedicated "Archived" button/area
   **Then** they can view and process archived cards

---

### Edge Cases

- What happens when the WebSocket connection drops during a pending decision? Does the system fall back to manual terminal input?
- How does the system handle prompts with timeout values (e.g., "Proceed? [y/N] (30s timeout)")?
- Can multiple mobile devices connect to the same host agent simultaneously? What happens if two users try to respond to the same prompt?
- How does the system distinguish between Claude Code's numbered options (1/2/3) and actual user input prompts requiring custom text?
- What happens if the terminal command produces non-interactive output mixed with prompts? How does the prompt detection algorithm distinguish between them?
- How does the system handle gestures when user long-presses but doesn't complete the swipe gesture?
- What happens when card stack exceeds screen height (more than 10 pending decisions)?

## Requirements *(mandatory)*

### Functional Requirements

**System & Connection:**
- **FR-001**: System MUST wrap a target CLI command using PTY to intercept stdout and write to stdin
- **FR-002**: System MUST detect interactive prompts from Claude Code using pattern matching for numbered options (1, 2, 3 format)
- **FR-003**: Host agent MUST serve a WebSocket server on a configurable port
- **FR-004**: Host agent MUST generate a QR code containing connection token and WebSocket endpoint URL
- **FR-005**: Mobile app MUST scan QR code to establish WebSocket connection with host agent
- **FR-015**: If WebSocket connection drops, system MUST automatically fall back to standard terminal passthrough within 1 second

**Card Display & Layout:**
- **FR-006**: Mobile app MUST display decision cards in a 3D stack layout (newest cards on top, processed cards move to bottom)
- **FR-007**: Mobile app MUST display status bar at top showing: connection status, session duration, color-coded environment badge, active card count and total card count (e.g., "Active: 3, Total: 7")
- **FR-008**: Card front surface MUST display: operation title, decision type indicator (optimal option 1/remember option 2/skip option 3), impact scope (affected files/functions)
- **FR-019**: Card front surface MUST display small metadata: duration (how long card has been pending), processed event count within session
- **FR-020**: Each session's cards MUST be displayed with unique light color scheme (randomly assigned but consistent within session, e.g., light blue, light green, beige, light gray) to visually distinguish between different sessions
- **FR-009**: Detailed prompt information (full command, options description) MUST be accessible via tap/click, not displayed on front surface

**Gesture Interactions:**
- **FR-010**: When user swipes right (→), system MUST send option "1\n" to the subprocess stdin via PTY
- **FR-011**: When user long-presses and swipes right (→), system MUST send option "2\n" (Claude Code remembers for future similar operations)
- **FR-012**: When user swipes left (←), system MUST send option "3\n" to subprocess (skip/cancel operation)
- **FR-013**: When user swipes up (↑), system MUST archive the card (remove from active stack but keep accessible)
- **FR-014**: Cards MUST remain displayed until processed, archived, or superseded by newer cards; no timeout mechanism
- **FR-21**: Processed cards MUST move to bottom of stack; next card becomes active

**UI & Styling:**
- **FR-016**: System MUST support dark mode UI with terminal-like aesthetics
- **FR-017**: System MUST display color-coded session badges (red=production, blue=local, yellow=staging)
- **FR-021**: System MUST include config file (`~/.codeswipe/config.json`) with: default WebSocket port (auto-increment if occupied), QR generation settings, session timeout settings
- **FR-022**: System MUST provide startup script (`run_agent.py`) that: loads config, starts WebSocket server, displays QR code in console
- **FR-023**: QR code generation MUST include session token in URL (e.g., `ws://host:port/ws?token=abc123`) for authentication
- **FR-024**: System MUST NOT handle cross-network connections (assumes client and host on same network or VPN)
- **FR-025**: System MUST implement automatic WebSocket reconnection with exponential backoff (max 30s interval) when connection drops
- **FR-026**: If Host Agent crashes, system MUST NOT auto-recover (manual restart required)
- **FR-027**: If Mobile App crashes, system MUST NOT auto-recover (manual restart required)
- **FR-028**: WebSocket reconnection MUST be automatic, but session state (cards, decisions) may be lost on crash (resync from host)
- **FR-029**: Host Agent MUST be launched via command: `codeswipe run claude` (wraps Claude Code CLI with PTY interception)
- **FR-030**: No additional complex setup required beyond: install package, run command, scan QR code with mobile app

### Key Entities *(include if feature involves data)*

- **Session**: Represents a pairing between mobile app and host agent
  - Attributes: sessionId, connectionToken, environment (production/staging/local), startTime, status (connected/disconnected/fallback), duration
  - Relationships: Has many DecisionCards

- **DecisionCard**: Represents a single Claude Code decision point
  - Attributes: cardId, operationTitle, decisionTypeIndicator (optimal/remember/skip), impactScope, createdAt, status (pending/processed)
  - Relationships: Belongs to Session, contains detailedInfo (full command, option descriptions)

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Developers receive mobile notification and see decision card within 5 seconds of Claude Code generating the prompt
- **SC-002**: 95% of decision cards are processed with a single gesture (swipe right, long-press swipe right, or swipe left) on first attempt
- **SC-003**: System maintains WebSocket connection with less than 2% disconnection rate during active sessions
- **SC-004**: When WebSocket disconnects, system falls back to terminal passthrough within 1 second
- **SC-005**: Mobile app displays new decision cards in under 500ms from prompt detection on host
- **SC-006**: Card stack displays and manages 10+ pending decisions without performance degradation
- **SC-007**: Archived cards remain accessible and can be processed later, persisting through app restarts and connection drops until explicitly processed
- **SC-008**: Terminal output is correctly structured and parsed to distinguish Claude Code decision points from regular output, with 98% accuracy in prompt detection
