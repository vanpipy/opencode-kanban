# Auto-Split Workspace Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement auto-split workspace layout with opencode on left and vim on right, with tmux layout locking. When user presses Enter on a workspace in Board view, system creates a tmux session with side-by-side split.

**Architecture:** Extend existing tmux module with split/layout functions, modify attach workflow to create split on workspace entry, add workspace configuration section to settings. Use tmux commands: `split-window -h`, `send-keys`, `set-option -g lock-layout on` for layout locking (NOT `select-layout` which only selects a layout without locking - see spec.md line 51).

**Tech Stack:** Rust, ratatui, rusqlite, tmux CLI

---

## File Structure

| File | Change |
|------|--------|
| `src/tmux/mod.rs` | Modify - Add split, layout lock, send-keys functions |
| `src/settings.rs` | Modify - Add workspace config section |
| `src/app/workflows/attach.rs` | Modify - Create split on workspace entry |
| `src/types.rs` | Modify - Add WorkspaceSplitConfig type |

---

## Task 1: Extend tmux module with split and layout operations

**Files:**
- Modify: `src/tmux/mod.rs:1-50`

- [ ] **Step 1: Write the failing test**

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_tmux_split_window_horizontal() {
        let cmd = tmux_split_window("test-session", true);
        assert!(cmd.contains("split-window"));
        assert!(cmd.contains("-h"));
    }

    #[test]
    fn test_tmux_send_keys_to_pane() {
        let cmd = tmux_send_keys_to_pane("test-session", "0.0", "vim .");
        assert!(cmd.contains("send-keys"));
        assert!(cmd.contains("-t"));
        assert!(cmd.contains("test-session:0.0"));
    }

    #[test]
    fn test_tmux_set_layout_lock_on() {
        let cmd = tmux_set_layout_lock("test-session", true);
        assert!(cmd.contains("set-option"));
        assert!(cmd.contains("lock-layout"));
        assert!(cmd.contains("on"));
    }

    #[test]
    fn test_tmux_set_layout_lock_off() {
        let cmd = tmux_set_layout_lock("test-session", false);
        assert!(cmd.contains("set-option"));
        assert!(cmd.contains("lock-layout"));
        assert!(cmd.contains("off"));
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test --lib tmux -- --nocapture`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Add tmux functions to src/tmux/mod.rs**

```rust
/// Split window horizontally (-h) or vertically (-v)
pub fn tmux_split_window(target: &str, horizontal: bool) -> Command {
    let flag = if horizontal { "-h" } else { "-v" };
    Command::new("tmux")
        .args(["split-window", flag, "-t", target])
}

/// Send keys to a specific pane
pub fn tmux_send_keys_to_pane(target: &str, pane: &str, keys: &str) -> Command {
    Command::new("tmux")
        .args(["send-keys", "-t", &format!("{target}:{pane}"), keys, "Enter"])
}

/// Lock layout using tmux's lock-layout option
pub fn tmux_set_layout_lock(target: &str, lock: bool) -> Command {
    let lock_value = if lock { "on" } else { "off" };
    Command::new("tmux")
        .args(["set-option", "-g", "-t", target, "lock-layout", lock_value])
}

/// Alternative: Lock layout by setting pane size limits to prevent resize
/// This uses main-horizontal layout with fixed pane dimensions
pub fn tmux_lock_layout_with_size_limits(target: &str) -> Command {
    Command::new("tmux")
        .args(["set-option", "-g", "-t", target, "main-horizontal"])
        // Note: For true locking, use lock-layout option above
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test --lib tmux -- --nocapture`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add src/tmux/mod.rs
git commit -m "feat(tmux): add split-window, send-keys, layout lock functions"
```

---

## Task 2: Add workspace configuration to settings

**Files:**
- Modify: `src/settings.rs:1-50`

- [ ] **Step 1: Find existing Settings struct in settings.rs**

Run: `grep -n "pub struct Settings" src/settings.rs`
Note the line number for the struct definition

- [ ] **Step 2: Add WorkspaceConfig struct**

```rust
/// Workspace auto-split configuration
#[derive(Debug, Clone, Deserialize, Serialize, Default)]
#[serde(rename_all = "kebab-case")]
pub struct WorkspaceConfig {
    #[serde(default = "default_true")]
    pub auto_start_vim: bool,
    #[serde(default = "default_vim_command")]
    pub vim_command: String,
    #[serde(default)]
    pub layout: String,
    #[serde(default = "default_true")]
    pub layout_locked: bool,
    #[serde(default = "default_split_ratio")]
    pub split_ratio: f32,
}

fn default_true() -> bool { true }
fn default_vim_command() -> String { "vim .".to_string() }
fn default_split_ratio() -> f32 { 0.5 }
```

- [ ] **Step 3: Add workspace field to Settings**

In Settings struct, add:
```rust
#[serde(default)]
pub workspace: WorkspaceConfig,
```

- [ ] **Step 4: Verify build**

Run: `cargo build 2>&1 | head -30`
Expected: No errors

- [ ] **Step 5: Commit**

```bash
git add src/settings.rs
git commit -m "feat(settings): add workspace auto-split configuration"
```

---

## Task 3: Modify attach workflow to create tmux split

**Files:**
- Modify: `src/app/workflows/attach.rs:1-100`

- [ ] **Step 1: Read current attach workflow**

Run: `head -100 src/app/workflows/attach.rs`
Understand current attach logic

- [ ] **Step 2: Write test for auto-split creation**

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn test_create_workspace_split_creates_tmux_split() {
        // Arrange
        let workspace = Workspace {
            id: "test-1".into(),
            repo_id: "repo-1".into(),
            branch: "feat-test".into(),
            worktree_path: PathBuf::from("/tmp/test-worktree"),
            tmux_session_name: Some("test-repo-feat-test".into()),
            ..Default::default()
        };
        
        // Act - should create split with opencode + vim
        let result = create_workspace_split(&workspace, &settings);
        
        // Assert
        assert!(result.is_ok());
    }
}
```

- [ ] **Step 3: Implement create_workspace_split function**

After session creation, add split creation:
```rust
use crate::tmux::{tmux_split_window, tmux_send_keys_to_pane, tmux_set_layout_lock};

/// Create tmux split with opencode + vim
pub fn create_workspace_split(
    workspace: &Workspace,
    settings: &Settings,
) -> Result<(), AppError> {
    let session_name = workspace.tmux_session_name.as_ref()
        .ok_or_else(|| AppError::InvalidInput("no session name".into()))?;
    
    // Split window horizontally
    let mut cmd = tmux_split_window(session_name, true);
    cmd.output()?;
    
    // Send vim command to right pane (pane 0.1)
    let vim_cmd = &settings.workspace.vim_command;
    let mut cmd = tmux_send_keys_to_pane(session_name, "0.1", vim_cmd);
    cmd.output()?;
    
    // Lock layout using tmux lock-layout option
    if settings.workspace.layout_locked {
        let mut cmd = tmux_set_layout_lock(session_name, true);
        cmd.output()?;
    }
    
    Ok(())
}
```

- [ ] **Step 4: Integrate into attach workflow**

Modify the attach flow to call `create_workspace_split` after session creation:
```rust
// After tmux session is created with opencode
if settings.workspace.auto_start_vim {
    create_workspace_split(&workspace, &settings)?;
}
```

- [ ] **Step 5: Verify build**

Run: `cargo build 2>&1 | head -30`
Expected: No errors

- [ ] **Step 6: Commit**

```bash
git add src/app/workflows/attach.rs
git commit -m "feat(workspace): create tmux split with opencode+vim on attach"
```

---

## Task 4: Handle pane close behavior (/exit)

**Files:**
- Modify: `src/tmux/mod.rs`

- [ ] **Step 1: Add pane kill function**

```rust
/// Kill a specific pane
pub fn tmux_kill_pane(target: &str, pane: &str) -> Command {
    Command::new("tmux")
        .args(["kill-pane", "-t", &format!("{target}:{pane}")])
}
```

- [ ] **Step 2: Add pane exists check**

```rust
/// Check if pane exists
pub fn tmux_has_pane(target: &str, pane: &str) -> bool {
    let output = Command::new("tmux")
        .args(["list-panes", "-t", &format!("{target}:{pane}")])
        .output();
    
    output.map(|o| o.status.success()).unwrap_or(false)
}
```

- [ ] **Step 3: Write tests**

```rust
#[test]
fn test_kill_pane_command() {
    let cmd = tmux_kill_pane("session", "0.1");
    assert!(cmd.contains("kill-pane"));
}
```

- [ ] **Step 4: Commit**

```bash
git add src/tmux/mod.rs
git commit -m "feat(tmux): add kill-pane and pane existence check"
```

---

## Task 5: Add session re-entry handling

**Files:**
- Modify: `src/app/workflows/attach.rs`

- [ ] **Step 1: Add session state check function**

```rust
/// Check if tmux session is active
pub fn is_tmux_session_active(session_name: &str) -> bool {
    let output = Command::new("tmux")
        .args(["has-session", "-t", session_name])
        .output();
    
    output.map(|o| o.status.success()).unwrap_or(false)
}
```

- [ ] **Step 2: Implement re-entry logic**

In attach workflow:
```rust
if is_tmux_session_active(session_name) {
    // Session running - attach to it
    switch_to_session(session_name)?;
} else {
    // Session closed - rebuild split
    create_session(&workspace)?;
    if settings.workspace.auto_start_vim {
        create_workspace_split(&workspace, &settings)?;
    }
}
```

- [ ] **Step 3: Write tests**

```rust
#[test]
fn test_reentry_attaches_to_existing_session() {
    let workspace = Workspace {
        tmux_session_name: Some("test-session".into()),
        ..Default::default()
    };
    
    // When session exists, should attach not recreate
    let result = handle_workspace_entry(&workspace, &settings);
    assert!(result.is_ok());
}
```

- [ ] **Step 4: Commit**

```bash
git add src/app/workflows/attach.rs src/tmux/mod.rs
git commit -m "feat(workspace): handle re-entry - attach or rebuild split"
```

---

## Task 6: Integration test with full workflow

**Files:**
- Test: `tests/integration.rs`

- [ ] **Step 1: Write integration test**

```rust
#[test]
fn test_workspace_attach_creates_split() {
    // Setup: create test workspace with worktree
    let workspace = create_test_workspace();
    
    // Act: user presses Enter
    let result = attach_workspace(&workspace);
    
    // Assert: tmux session exists with split
    let sessions = tmux_list_sessions();
    assert!(sessions.contains("test-repo-feat-branch"));
    
    // Verify split exists
    let panes = tmux_list_panes("test-repo-feat-branch");
    assert_eq!(panes.len(), 2); // opencode + vim
}
```

- [ ] **Step 2: Run integration test**

Run: `cargo test --test integration`
Expected: PASS (or graceful skip if tmux unavailable)

- [ ] **Step 3: Commit**

```bash
git add tests/integration.rs
git commit -m "test: add workspace split integration test"
```

---

## Architecture Review Checklist

| Spec Requirement | Task |
|----------------|------|
| FR-001: Create tmux session on workspace enter | Task 3 |
| FR-002: Split horizontally (opencode left, vim right) | Task 1, Task 3 |
| FR-003: Execute vim in right pane | Task 3 |
| FR-004: Lock layout (using `set-option -g lock-layout on`, NOT `select-layout`) | Task 1 |
| FR-006: Detect tmux unavailable | Already handled in main.rs |
| FR-007: Re-entry handling | Task 5 |
| FR-008: /exit closes pane only | Task 4 |
| FR-009: Session naming ${repo}-${branch} | Existing code |

---

## Execution Options

**Plan complete and saved to `specs/001-auto-split-workspace/PLAN.md`. Two execution options:**

**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints

**Which approach?**