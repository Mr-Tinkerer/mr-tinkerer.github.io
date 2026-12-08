---
title: Claude Code Glossary
description: Terms used across the Claude Code bucket on the daily-driver laptop.
tags:
  - glossary
  - Claude-Code
---

## Overview

This page documents terms used across the Claude Code bucket.

---

## Claude Code

Anthropic's agentic coding assistant, run here as a CLI inside `xfce4-terminal` on the daily-driver laptop. Sessions can run for minutes, finish while another window has focus, or stop to ask for input or permission. The notification hook exists for those cases. User-level configuration lives in `~/.claude/settings.json`. See [Claude Code documentation](https://docs.claude.com/en/docs/claude-code/overview).

## Hook

A user-defined shell command that Claude Code runs automatically when a specific event occurs, configured under `hooks` in `settings.json`. Claude Code passes event details to the command as JSON on stdin, including `session_id`, `cwd`, and event-specific fields. The laptop uses one hook script, `notify.sh`, registered on three events, to send desktop notifications. See [Claude Code hooks reference](https://docs.claude.com/en/docs/claude-code/hooks).

## Hook Event

The lifecycle point that triggers a hook. Three are used here: `UserPromptSubmit` (a prompt was sent), `Stop` (Claude finished responding; its payload includes `last_assistant_message`), and `Notification` (Claude Code needs the user, for example for a permission prompt; its payload includes `message`). The event name arrives in the `hook_event_name` field. See [Claude Code hooks reference](https://docs.claude.com/en/docs/claude-code/hooks).

## notify-send

The `libnotify` command-line client that sends a desktop notification over D-Bus to whichever notification daemon is running, which is DankMaterialShell on this laptop. The hook uses `-a` for the app name and `-n` for the app icon. See [notify-send(1)](https://man.archlinux.org/man/notify-send.1).

## niri msg

Niri's IPC client. `niri msg --json focused-window` prints the focused window as JSON, and its `id` field identifies the window. The hook uses that ID to tell whether the terminal running the session is still focused. See [Niri IPC (wiki)](https://github.com/YaLTeR/niri/wiki/IPC).
