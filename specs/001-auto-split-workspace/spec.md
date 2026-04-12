# Feature Specification: Auto-split Workspace

**Feature Branch**: `[001-auto-split-workspace]`
**Created**: 2026-04-13
**Status**: Draft
**Input**: User description: "Implement auto-split workspace layout with opencode on left and vim on right, with tmux layout locking"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Workspace Auto-Split on Entry (Priority: P1)

User presses Enter on a workspace in the Board view, and the system automatically creates a side-by-side split with opencode on the left and vim on the right.

**Why this priority**: This is the core value proposition - enabling a seamless dual-pane development environment without manual setup.

**Independent Test**: Can be fully tested by pressing Enter on any workspace and verifying the split layout appears with correct positioning.

**Acceptance Scenarios**:

1. **Given** User is in Board view with a workspace selected, **When** User presses Enter, **Then** A tmux session is created with opencode running in the left pane and vim running in the right pane
2. **Given** Workspace entry is triggered, **When** The split is created, **Then** The layout is locked preventing manual resize
3. **Given** Split layout is active, **When** User runs `/exit` in opencode pane, **Then** The left tmux pane closes and user returns to terminal

---

### User Story 2 - Vim Companion in Right Pane (Priority: P2)

When workspace opens with auto-split, vim automatically starts in the right pane with the worktree directory as the working directory.

**Clarification**: Editor is configurable via settings (default: `vim`). User can specify alternative editors (e.g., nvim, emacs) in configuration.

**Why this priority**: Provides a complete development environment out-of-the-box without requiring users to manually start vim.

**Independent Test**: Can be fully tested by verifying vim process is running in right pane with correct working directory.

**Acceptance Scenarios**:

1. **Given** Workspace opens with auto-split enabled, **When** The right pane is created, **Then** vim is started with `vim .` using the worktree path as cwd
2. **Given** Vim is running in right pane, **When** User executes `:q` to quit vim, **Then** The right tmux pane closes while left pane remains active

---

### User Story 3 - Layout Locking (Priority: P2)

The tmux layout is locked after creation to prevent accidental resize and maintain the opencode/vim split ratio.

**Why this priority**: Ensures consistent user experience and prevents workflow disruption from accidental layout changes.

**Independent Test**: Can be fully tested by attempting to resize panes manually and verifying resize is prevented.

**Clarification**: The spec originally listed `select-layout -u` which incorrectly unlocks layouts. The correct mechanism is to use pane size limits or `tmux set -g lock-layout on`.

**Acceptance Scenarios**:

1. **Given** Split layout is created, **When** User attempts to drag/resize panes manually, **Then** The resize is prevented by tmux layout lock (`select-layout -u`)
2. **Given** Layout is locked, **When** User tries to open additional windows via tmux, **Then** The operation is blocked or restricted
3. **Given** Split layout is created, **When** The system is configured, **Then** The split ratio defaults to 50/50 (configurable via settings)

---

### Edge Cases

- What happens when tmux is not installed or unavailable?
- How does system handle when opencode or vim fails to start?
- What occurs if user tries to re-enter an already-active workspace session?
- How does the system behave if the worktree path no longer exists?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST create a tmux session when user enters a workspace with auto-split enabled
- **FR-002**: System MUST split the tmux window horizontally with opencode on left and vim on right
- **FR-003**: System MUST execute `vim .` in the right pane using the worktree path as working directory
- **FR-004**: System MUST prevent pane resize via tmux layout locking mechanism (using `select-layout` to save layout, then `select-layout -u` is NOT the lock command - alternative: `tmux set -g lock-layout on` or pane size limits)
- **FR-004a**: System MUST provide configuration for split ratio (default 50/50, configurable)
- **FR-005**: System MUST support returning to terminal when user exits opencode or vim (no automatic session rebuild)
- **FR-006**: System MUST detect if tmux is unavailable and display appropriate error message
- **FR-007**: System MUST allow user to re-enter an existing workspace: if session is running, attach to it; if session is closed, rebuild the split layout
- **FR-007a**: Clarification: "re-enter" means attach to the existing running session if tmux session is active; if the session has been closed (both panes exited), rebuild the split from scratch
- **FR-008**: System MUST close only the affected pane when `/exit` is run in opencode, preserving the tmux window
- **FR-009**: System MUST name tmux sessions using `${repo}-${branch}` format for identification
- **FR-010**: System MUST allow configurable editor (default: `vim`, configurable via settings)

### Key Entities

- **Workspace**: Represents a repo:branch combination with associated tmux session and worktree path
- **TmuxSession**: Manages the tmux session lifecycle including creation, pane management, and layout locking
- **SplitLayout**: Defines the left/right pane configuration with opencode and vim processes

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: User can enter a workspace and see opencode+vim split within 5 seconds of pressing Enter
- **SC-002**: Layout remains stable at 50/50 split ratio throughout the session (no drift) - configurable via settings
- **SC-003**: User can complete a full development workflow (opencode edit → `:wq` vim → return to terminal) without session issues
- **SC-004**: Re-entering a workspace that was previously exited restores the split without rebuild errors (if session closed: rebuild; if session running: attach)
- **SC-005**: Manual pane resize attempts are rejected by tmux layout lock
- **SC-006**: Tmux sessions are named using `${repo}-${branch}` format for easy identification

## Assumptions

- Users have tmux installed and available on PATH
- Users have both opencode and vim (or configured editor) installed
- Worktree paths remain valid for the duration of the workspace session
- The tmux socket `opencode-kanban` is available for session management
- Users are familiar with basic tmux navigation but do not need to manually configure splits
- Tmux sessions are named using `${repo}-${branch}` format (e.g., `opencode-kanban-feat-123`)
