---
title: Claude Code Desktop Notifications on Niri
description: A Claude Code hook script that sends a desktop notification on the CachyOS/Niri laptop when a task finishes or needs input, suppressed while the session's terminal window is still focused.
tags:
  - Laptop
  - Claude-Code
  - Niri
  - Notifications
---

## Overview

A [[Claude-Code-glossary#Hook|hook]] script for [[Claude-Code-glossary#Claude Code|Claude Code]] on the daily-driver laptop sends a desktop notification when a session finishes or needs input. The notification is skipped while the terminal window that received the prompt still has focus. The setup targets the [[Daily-driver-laptop/Gigabyte-Gaming-A16-Ga6h/Gigabyte-gaming-a16-ga6h-glossary#Niri|Niri]] compositor with `xfce4-terminal` and DankMaterialShell as the notification daemon.

---

## Files

| File | Live path | Purpose |
|---|---|---|
| [notify.sh](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Daily%20Driver%20Laptop/claude-notification/notify.sh) | `~/.claude/notify.sh` | Hook script run on every registered event |
| [clawd.svg](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Daily%20Driver%20Laptop/claude-notification/clawd.svg) | `~/.claude/clawd.svg` | Mascot icon shown as the notification's app icon |
| [settings.json](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Daily%20Driver%20Laptop/claude-notification/settings.json) | `~/.claude/settings.json` | Claude Code user settings that register the hooks |

The repository holds copies. The live files are in `~/.claude/`, so changes there must be copied back to the repository.

---

## How the Hook Works

Claude Code runs `notify.sh` on three [[Claude-Code-glossary#Hook Event|hook events]] and passes event details as JSON on stdin. The script reads fields with `jq`.

| Event | Action |
|---|---|
| `UserPromptSubmit` | Saves the focused window ID and the prompt text; sends nothing |
| `Stop` | Sends `Done: <prompt>` with the last assistant message as the body |
| `Notification` | Sends `Needs you: <prompt>` with Claude Code's notification message as the body |

**Focus tracking:** On `UserPromptSubmit`, the window focused at that moment is the terminal running the session. The script stores its ID from [[Claude-Code-glossary#niri msg|`niri msg`]] `--json focused-window` in `${XDG_RUNTIME_DIR}/claude-niri-<session_id>`, and the prompt in a matching `.task` file.

**Suppression:** On `Stop` and `Notification`, the script compares the currently focused window ID with the saved one and exits without notifying when they match.

**Text formatting:** The title uses the first 60 characters of the prompt and falls back to the project folder name (the last component of `cwd`). The body is cut to 160 characters, and `&`, `<`, and `>` are escaped because the notification daemon renders markup. The folder name is appended to the body.

**Sending:** [[Claude-Code-glossary#notify-send|notify-send]] runs as `notify-send -a "Claude Code" -n "$ICON" -- "$title" "$message ($dir)"`. The `--` stops a title that begins with `-` from being parsed as an option.

---

## Installation Steps

1. **Install Dependencies:** Niri and a notification daemon must already be running.
    ```bash
    sudo pacman -S --needed libnotify jq
    ```
2. **Install the Script and Icon:** Copy `notify.sh` and `clawd.svg` to `~/.claude/`, then make the script executable:
    ```bash
    chmod +x ~/.claude/notify.sh
    ```
3. **Back Up the Settings:** Copy `~/.claude/settings.json` before editing it.
4. **Register the Hooks:** Under `hooks` in `~/.claude/settings.json`, add a `command` hook running `~/.claude/notify.sh` for each of `UserPromptSubmit`, `Stop`, and `Notification`. The Claude Code `/update-config` skill can write these entries. The structure for one event:
    ```json
    "Stop": [
      { "hooks": [ { "type": "command", "command": "~/.claude/notify.sh" } ] }
    ]
    ```
5. **Restart Claude Code:** Hooks load at startup. Run `/hooks` inside Claude Code to list the loaded hooks.

---

## Verification

Ask Claude Code to run `sleep 10`, then switch focus to another window before it finishes. A `Done:` notification with the mascot icon appears. Repeat while keeping the terminal focused; no notification appears.

---

## Troubleshooting

### No Notification at All

**Isolation:** Run `notify-send test`. If no notification appears, the problem is the notification daemon, not the hook. If it appears, confirm with `/hooks` that all three events are registered and that `~/.claude/notify.sh` is executable.

### Mascot Icon Not Shown

**Mechanism:** `notify-send -i` sets the notification image, while `-n` sets the app icon.

**The Problem:** With `-i`, DankMaterialShell does not show the SVG as the notification's icon.

**The Requirement:** Pass the icon with `-n` (app icon), as `notify.sh` does.

### Notifications Missing When Switching Tabs

**Mechanism:** Suppression compares Niri window IDs, and all tabs of one `xfce4-terminal` window share a single ID.

**The Problem:** Switching to another tab in the same window still counts as "focused", so the notification is suppressed.

**The Requirement:** Run each Claude Code session in its own terminal window, not in a tab.
