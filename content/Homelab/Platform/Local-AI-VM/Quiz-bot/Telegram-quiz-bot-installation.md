---
title: Telegram Quiz Bot Installation on Local-AI VM
description: Installing the Telegram quiz bot on the Local-AI VM as a systemd user service backed by the llama-server Quizzer preset, including note layout, token setup, pairing, and maintenance.
tags:
  - Homelab
  - Local-AI-VM
  - Quiz-bot
  - Telegram
  - systemd
---

## Overview

This page installs the [[Telegram-quiz-bot-overview|Telegram quiz bot]] on the Local-AI VM (Fedora Server) as a systemd user service that depends on the local `llama-server` router. Every step runs as the `ai` user that owns both services.

---

## Prerequisites

- **llama.cpp:** `llama-server` built and installed as in [[Homelab/Platform/Local-AI-VM/Llama.cpp/Build-and-cpu-tuning|Llama.cpp build and CPU tuning]].
- **llama-server unit:** The router service from [[Homelab/Platform/Local-AI-VM/Llama.cpp/Serving-as-a-service|Llama.cpp serving as a service]], listening on `127.0.0.1:9931`.
- **Model:** A GGUF model for the `Quizzer` preset. The tested model is Qwen3.5-2B, Q4_K_M.
- **Python 3:** Standard library only; tested on Python 3.14.
- **Telegram account:** Used to create the bot through @BotFather.

---

## Files

| File | Install path | Source |
|---|---|---|
| `quizbot.py` | `~/quiz/` | [quizbot.py](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Homelab/Local-AI%20VM/Quizzer/quizbot.py) |
| `quizbot.service` | `~/.config/systemd/user/` | [quizbot.service](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Homelab/Local-AI%20VM/Service/quizbot.service) |
| `llama-server.service` | `~/.config/systemd/user/` | [llama-server.service](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Homelab/Local-AI%20VM/Service/llama-server.service) |
| `presets.ini` | `~/` | [presets.ini](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Homelab/Local-AI%20VM/Service/presets.ini) |

The bot also creates two private runtime files: `~/quiz/token` (the bot token) and `~/quiz/state.json` (paired chat and schedule). Neither belongs in version control.

---

## Installation Steps

1. **Arrange the Notes:** The script expects top-level folders named `Level 1`, `Level 2`, and so on (one per term), each containing one folder per course:
    ```
    <vault>/
      Level 1/
        Networking/
          Subnetting.md
      Level 2/
        Databases/
          Joins.md
    ```
    At least one `Level N` folder is required; other top-level folders are ignored. On the Local-AI VM, `VAULT` points to the school notes vault synced under `~/syncthing/Obsidian/`. The script only reads the notes, so a read-only mount is an additional safeguard.

2. **Copy the Files:**
    ```bash
    mkdir -p ~/quiz ~/.config/systemd/user
    cp quizbot.py ~/quiz/
    cp quizbot.service llama-server.service ~/.config/systemd/user/
    cp presets.ini ~/
    ```

3. **Adapt the Paths:**
    - In `~/quiz/quizbot.py`, set `VAULT` to the notes folder.
    - In `llama-server.service`, set `WorkingDirectory` to the llama.cpp `build/bin` directory and the `--models-preset` path in `ExecStart` to `presets.ini`.
    - In `~/presets.ini`, set `model =` under `[Quizzer]` to the GGUF path and `threads` under `[*]` to the core count.

4. **Start the Model Server:** Enable linger so user services keep running after logout, then start the router and confirm that the `Quizzer` preset is listed:
    ```bash
    sudo loginctl enable-linger "$USER"
    systemctl --user daemon-reload
    systemctl --user enable --now llama-server
    curl -s http://127.0.0.1:9931/v1/models | grep -o '"Quizzer"' | head -1
    ```
    If `llama-server` was already running, use `systemctl --user restart llama-server` so it rereads the preset file.

5. **Test Without Telegram:** Generate one question and grade it twice, once with the reference answer and once with a nonsense answer:
    ```bash
    python3 ~/quiz/quizbot.py test 1
    ```

6. **Store the Bot Token:** In Telegram, send `/newbot` to @BotFather and copy the token. Write it to a file readable only by the owner:
    ```bash
    (umask 077; read -rsp "Token: " t; echo; printf %s "$t" > ~/quiz/token)
    ```
    `quizbot.service` has `ConditionPathExists=%h/quiz/token`, so the service does not start until this file exists.

7. **Start and Pair:** Start the bot and read the pairing code from the journal:
    ```bash
    systemctl --user enable --now quizbot
    journalctl --user -u quizbot -n 5 --no-pager
    ```
    Send the logged `/start <code>` line to the bot from a private chat, then send `/quiz`.

> [!warning] **Caveat: Token File in the Repository**
> The public repository contains an empty `Quizzer/token` placeholder. Never commit the real token. A leaked token lets anyone control the bot; revoke it through @BotFather with `/revoke` if it is ever exposed.

---

## Service Unit Details

**Ordering:** `quizbot.service` declares `After=llama-server.service` and `Wants=llama-server.service`, so starting the bot also starts the model server.

**Restart policy:** `Restart=always` with `RestartSec=30`. Transient Telegram or model errors inside the main loop are logged and retried after 30 seconds without exiting.

**Logging:** The script prints unbuffered to stdout, so all output appears in the user journal.

---

## Verification

A successful installation shows `next quiz: <day> <time>` in `journalctl --user -u quizbot`, `/quiz` returns a question in Telegram after up to two minutes, and an answer returns a verdict followed by the reference answer.

---

## Maintenance

| Task | Command or action |
|---|---|
| Follow the logs | `journalctl --user -u quizbot -f` |
| Change the model | Edit `model =` under `[Quizzer]` in `~/presets.ini`, then `systemctl --user restart llama-server` |
| Apply script changes | `systemctl --user restart quizbot` |
| Pair a different chat | Stop `quizbot`, delete `~/quiz/state.json` (this also resets the schedule), start it, and pair again |

**Tunable settings:** The constants at the top of `quizbot.py` control behavior: `CURRENT_LEVEL_CHANCE`, `QUIZ_HOURS`, `DEFAULT_FREQUENCY`, `MAX_QUESTION_WORDS`, `LLM_URL`, and `MODEL`. Their current values are listed in [[Telegram-quiz-bot-overview|the overview]].
