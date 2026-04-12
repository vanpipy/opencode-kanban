# TASKS.md — Auto-Split Workspace Implementation

**Generated:** 2026-04-13  
**Feature:** 001-auto-split-workspace  
**Spec:** `spec.md`  
**Plan:** `plan.md`

---

## Task Dependencies

```
Task 1 (tmux module) ──────┐
                           ├─> Task 3 (attach workflow)
Task 2 (settings) ─────────┤
                           │
Task 4 (pane handling) ───┼─> Task 5 (re-entry)
                           │
Task 5 ────────────────────┼─> Task 6 (integration test)
```

**Critical Path:** Task 1 → Task 2 → Task 3 → Task 6

---

## Task 1: Extend tmux module with split and layout operations

**Priority:** P1  
**Files:** `src/tmux/mod.rs`  
**Dependencies:** None

### Steps

- [ ] **1.1** Write failing test for `tmux_split_window` (horizontal split)
- [ ] **1.2** Write failing test for `tmux_send_keys_to_pane`
- [ ] **1.3** Write failing test for `tmux_select_layout_lock`
- [ ] **1.4** Run tests to verify failure: `cargo test --lib tmux`
- [ ] **1.5** Implement `tmux_split_window(target: &str, horizontal: bool) -> Command`
- [ ] **1.6** Implement `tmux_send_keys_to_pane(target: &str, pane: &str, keys: &str) -> Command`
- [ ] **1.7** Implement `tmux_select_layout_lock(target: &str) -> Command`
- [ ] **1.8** Implement `tmux_select_layout_undo(target: &str) -> Command` (for unlock)
- [ ] **1.9** Run tests to verify pass: `cargo test --lib tmux`
- [ ] **1.10** Commit: `feat(tmux): add split-window, send-keys, layout lock functions`

---

## Task 2: Add workspace configuration to settings

**Priority:** P1  
**Files:** `src/settings.rs`  
**Dependencies:** None

### Steps

- [ ] **2.1** Find existing `Settings` struct definition in `src/settings.rs`
- [ ] **2.2** Add `WorkspaceConfig` struct with fields: `auto_start_vim`, `vim_command`, `layout`, `layout_locked`, `split_ratio`
- [ ] **2.3** Add `workspace: WorkspaceConfig` field to `Settings` struct
- [ ] **2.4** Verify build: `cargo build 2>&1 | head -30`
- [ ] **2.5** Commit: `feat(settings): add workspace auto-split configuration`

---

## Task 3: Modify attach workflow to create tmux split

**Priority:** P1  
**Files:** `src/app/workflows/attach.rs`  
**Dependencies:** Task 1, Task 2

### Steps

- [ ] **3.1** Read current attach workflow in `src/app/workflows/attach.rs` (first 100 lines)
- [ ] **3.2** Write test for `create_workspace_split` function
- [ ] **3.3** Implement `create_workspace_split(workspace: &Workspace, settings: &Settings) -> Result<(), AppError>`
- [ ] **3.4** Integrate into attach workflow: call `create_workspace_split` after session creation when `settings.workspace.auto_start_vim` is true
- [ ] **3.5** Verify build: `cargo build 2>&1 | head -30`
- [ ] **3.6** Commit: `feat(workspace): create tmux split with opencode+vim on attach`

---

## Task 4: Handle pane close behavior (/exit)

**Priority:** P2  
**Files:** `src/tmux/mod.rs`  
**Dependencies:** Task 1

### Steps

- [ ] **4.1** Implement `tmux_kill_pane(target: &str, pane: &str) -> Command`
- [ ] **4.2** Implement `tmux_has_pane(target: &str, pane: &str) -> bool`
- [ ] **4.3** Write tests for both functions
- [ ] **4.4** Commit: `feat(tmux): add kill-pane and pane existence check`

---

## Task 5: Add session re-entry handling

**Priority:** P2  
**Files:** `src/app/workflows/attach.rs`, `src/tmux/mod.rs`  
**Dependencies:** Task 3, Task 4

### Steps

- [ ] **5.1** Implement `is_tmux_session_active(session_name: &str) -> bool` in tmux module
- [ ] **5.2** Write test for session state check
- [ ] **5.3** Implement re-entry logic in attach workflow:
      - If session active → attach to existing
      - If session closed → rebuild split
- [ ] **5.4** Write test for re-entry behavior
- [ ] **5.5** Commit: `feat(workspace): handle re-entry - attach or rebuild split`

---

## Task 6: Integration test with full workflow

**Priority:** P2  
**Files:** `tests/integration.rs`  
**Dependencies:** Task 5

### Steps

- [ ] **6.1** Write integration test `test_workspace_attach_creates_split`
- [ ] **6.2** Verify test creates tmux session with split (2 panes)
- [ ] **6.3** Run integration test: `cargo test --test integration` (expect pass or graceful skip if tmux unavailable)
- [ ] **6.4** Commit: `test: add workspace split integration test`

---

## Spec Requirements Mapping

| Requirement | Task | Status |
|-------------|------|--------|
| FR-001: Create tmux session on workspace enter | Task 3 | Pending |
| FR-002: Split horizontally (opencode left, vim right) | Task 1, Task 3 | Pending |
| FR-003: Execute vim in right pane | Task 3 | Pending |
| FR-004: Lock layout | Task 1 | Pending |
| FR-004a: Configurable split ratio | Task 2 | Pending |
| FR-005: Return to terminal on exit | Task 4 | Pending |
| FR-006: Detect tmux unavailable | Existing | Done |
| FR-007: Re-entry handling | Task 5 | Pending |
| FR-008: /exit closes pane only | Task 4 | Pending |
| FR-009: Session naming ${repo}-${branch} | Existing | Done |
| FR-010: Configurable editor | Task 2 | Pending |

---

## Execution Notes

- **Prerequisites:** tmux CLI available on PATH
- **Test isolation:** Use isolated tmux socket for tests (e.g., `opencode-kanban-test`)
- **Build verification:** Run `cargo build` and `cargo test` after each task
- **Commit strategy:** One commit per task with clear, conventional messages
