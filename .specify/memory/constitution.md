<!--
========================================
SYNC IMPACT REPORT
========================================
Version Change: 1.0.0 → 1.1.0 (Claude Code integration refinements)
Modified Principles:
  - II. Metaphor: Mission Control → II. Metaphor: Mission Control (DECISION CARD METAPHOR)
    * Changed: From generic structured output to specific decision card architecture
    * Added: Front surface requirements (concise title, decision type, impact scope)
    * Rationale: Now explicitly ties to Claude Code's decision-point mechanism (options 1/2/3)

  - IV. Mobile Design: Card Stack Interface → IV. Mobile Design: Decision-Only Card Stack
    * Major Redesign: From generic swipe mappings to direct Claude Code option mapping
    * Added: Interface layout (status bar + 3D card stack)
    * Added: Explicit gesture-to-option mappings (swipe right=1, long-press right=2, swipe left=3)
    * Added: Swipe up gesture for archiving cards
    * Added: Card metadata display (duration, event count)
    * Added: Session distinguishing colors (light color schemes)
    * Added: Status bar active/total card counts
    * Added: Card behavior (newest on top, processed to bottom, no timeout, archived accessible)
    * Changed: Removed "Dashboard" concept - replaced with persistent status bar
    * Removed: Generic concepts ("Dashboard", "Defer") not compatible with Claude Code workflow
    * Rationale: Seamless integration with Claude Code's 1/2/3 option pattern, eliminates ambiguity

Added Sections:
  - None (refinements only)

Removed Sections:
  - None (conceptual refactoring, not section removal)

Templates Requiring Updates: None

Follow-up TODOs: None
========================================
-->

# CodeSwipe Constitution

## Core Principles

### I. Event Timeline: Strict FIFO Processing
Event processing MUST follow strict First-In-First-Out order to preserve the causal logic of script execution.

**Rationale**: Script execution order is non-negotiable. Events must be processed in the exact sequence they occur to maintain logical consistency and prevent race conditions that could corrupt the terminal state.

### II. Metaphor: Mission Control (DECISION CARD METAPHOR)
**Decision Card Architecture**: The mobile interface MUST present all information through decision cards. Each card represents a single user decision point triggered by Claude Code requesting input, confirmation, or choice.

**Front Surface Requirements** (immediately visible without interaction):
- Concise title summarizing the decision (one sentence)
- Decision type indicator (code modification, file operation, confirmation required, option selection)
- Impact scope (affected files, modules, or functions)

**Content Access**: Detailed information (code diffs, full explanations, option lists) accessible via tap/click, never displayed on front surface.

**Rationale**: Like a NASA mission control center, operators need immediate visibility into critical decisions without information overload. Card stacks provide spatial organization where front surfaces show decision priorities and content provides deep-dive details. Claude Code automates most operations; only decision points require mobile interactions.

### III. Host Agent: Transparent Wrapper Pattern
The host agent MUST use a non-intrusive transparent wrapper pattern that allows physical keyboard override at any time.

**Rationale**: Users must retain full control of their terminal. The agent should observe and augment functionality without capturing or blocking native terminal behavior. Physical keyboard input always takes precedence over remote/mobile interactions.

### IV. Mobile Design: Decision-Only Card Stack
**Single Card Type**: ONLY decision cards permitted. Cards generated exclusively when Claude Code requires user decisions (presents numbered options 1, 2, 3).

**Interface Layout**:
- **Status Bar** (top, persistent): Shows connection status, session duration, color-coded environment badge, active card count and total card count (e.g., "Active: 3, Total: 7")
- **3D Card Stack** (remaining area): Cards arranged in depth stack, newest on top, processed cards move to bottom, archived cards accessible via separate view

**Front Surface Display** (fixed, immediately visible):
- Operation title (concise, one sentence summary)
- Decision type indicator (optimal option 1 / remember option 2 / skip option 3)
- Impact scope (affected files, functions, or modules)
- Small metadata: duration (how long card has been pending), processed event count within session

**Session Distinguishing**:
- Each session's cards displayed with unique light color scheme (randomly assigned but consistent within session, e.g., light blue, light green, beige, light gray) to visually distinguish between different sessions

**Swipe Gesture Mappings** (directly map to Claude Code options):
- **Swipe Right (→)**: Send option "1\n" (execute/optimal choice)
- **Long-press Swipe Right (→)**: Send option "2\n" (remember for future similar operations - Claude Code handles memory)
- **Swipe Left (←)**: Send option "3\n" (skip/cancel operation)
- **Swipe Up (↑)**: Archive card (remove from active stack but keep accessible for later processing)
- **Tap card**: View detailed information (full command text, option descriptions)

**Card Behavior**:
- Cards remain displayed until processed, archived, or superseded by newer cards
- No timeout mechanism - cards persist until explicit user action
- Processed cards move to bottom of stack; next card becomes active
- Archived cards persist through app restarts and connection drops until explicitly processed

**Rationale**: Claude Code automates most operations silently, only interrupting with numbered options (1/2/3) when decisions are required. Direct gesture-to-option mapping eliminates ambiguity. Minimal gesture set (right, long-press right, left, up) reduces cognitive load. Card stack spatial metaphor matches mental model of pending decisions queue. Status bar provides persistent session awareness without separate dashboard screen. Archive gesture (up) allows workflow flexibility for managing multiple pending decisions.

### V. Consistency: WebSocket State Synchronization
Maintain strict synchronization between Mobile (Client) and PC (Host) states via WebSocket.

**Rationale**: State divergence between client and host is unacceptable. The WebSocket channel must guarantee consistency through bidirectional state synchronization, event ordering, and comprehensive error handling to prevent the mobile view from displaying stale or incorrect terminal state.

## WebSocket Communication Standards

- **Protocol**: WebSocket with JSON message format
- **State Synchronization**: Full state payload on connection + delta updates
- **Event Ordering**: Message sequence numbers for FIFO enforcement
- **Heartbeat**: Client-to-server ping/pong every 30 seconds
- **Reconnection**: Automatic backoff every 30 second, state resync on reconnect
- **Decision Card Protocol**: Decision cards transmitted as complete objects with front surface data and content data. Card order MUST be preserved exactly as generated by host agent.

## Development Workflow

1. **Feature Design**: All features MUST be specified with user stories, acceptance scenarios, and clear priorities (P1/P2/P3)
2. **Test-First**: Contract tests written before implementation (tests must FAIL first)
3. **State Isolation**: Each user story must be independently testable and deployable
4. **Integration Points**: WebSocket contracts and data models defined in Phase 1 of planning
5. **Documentation**: Quickstart guides required for all user-facing features
6. **Decision Card RFC**: All decision types documented in `.specify/decisions/` with title format, type taxonomy, and impact scope conventions.

## Governance

This constitution governs all CodeSwipe development decisions. All pull requests and code reviews MUST verify compliance with these principles.

**Amendment Process**:
1. Proposed changes documented in `/specs/constitution-amendment-[#]/spec.md`
2. Technical review of impact on existing features
3. Community discussion period (minimum 3 days)
4. Approval by project maintainers
5. Version bump and synchronization across all documentation

**Compliance Review**:
- All new features checked against constitution in planning phase
- Architecture decisions justified against principles
- Breaking changes require constitution compliance audit
- Test coverage MUST include: FIFO guarantee tests, state synchronization tests, card rendering tests (front surface only), swipe gesture contract tests

**Version**: 1.1.0 | **Ratified**: 2025-11-21 | **Last Amended**: 2025-11-21
