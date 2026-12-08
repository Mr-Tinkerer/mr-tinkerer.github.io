---
title: Llama.cpp Serving as a Service on Local-AI VM (Fedora)
description: Running llama-server persistently as a localhost-only systemd user unit in router mode with a preset file on the Local-AI VM.
tags:
  - Homelab
  - Llama.cpp
---

## Overview

This page covers running llama-server persistently as a systemd user unit on the Local-AI VM and serving several models through one router with a preset file.

## Manual Server Execution

Run the server manually first to verify configuration:

```bash
llama-server --host 0.0.0.0 -t 4 -c 28762 -m ~/models/Gemma-3-4B_gemma-3-4b-it-Q4_K_M.gguf
```

### Firewall Configuration

The server initially wasn't reachable from another machine on `10.10.0.5:8080` — Fedora's `firewalld` was running and blocking the port. Disabling it resolved this.

## Runtime Model Selection

Passing a directory instead of a single file (`--models-dir ~/models`) lets llama-server's built-in web UI pick any downloaded model at request time, including vision-capable ones, instead of hard-coding one model per server start. The current unit replaces `--models-dir` with a preset file (see below).

## Systemd Service Configuration

A systemd service keeps `llama-server` running persistently and restarts it on failure. The maintained unit file is stored in the infrastructure repository: [llama-server.service](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Homelab/Local-AI%20VM/Service/llama-server.service).

### ExecStart Configuration

The current `ExecStart` line runs `llama-server` in router mode:

```
ExecStart=llama-server --host 127.0.0.1 --port 9931 --no-ui --sleep-idle-seconds 300 --models-max 1 --models-preset /home/ai/presets.ini
```

### Service Details

- **Localhost only:** Bound to `127.0.0.1`. All clients (Open WebUI and the [[Homelab/Platform/Local-AI-VM/Quiz-bot/Telegram-quiz-bot-overview|Telegram quiz bot]]) run on the VM itself, so no LAN listener or API key is needed. See [[LLM Services Configuration and API Setup on Local-AI VM (Fedora)#Localhost-Only Binding|localhost-only binding]].
- **Router mode with presets:** `--models-preset` replaces `--models-dir`. Only models defined in [presets.ini](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Homelab/Local-AI%20VM/Service/presets.ini) are offered, each with its own context size and sampling settings.
- **One model at a time:** `--models-max 1` keeps a single model loaded, since the VM has 8 GB of RAM.
- **Idle unload:** `--sleep-idle-seconds 300` unloads the model after five idle minutes, returning its RAM to the VM.
- **No built-in UI:** `--no-ui` disables the llama.cpp web UI because Open WebUI is the front-end.
- **Non-default port:** `9931` instead of `8080`, because the llama.cpp default port is expected to change in a future release.
- **Working directory:** `/opt/llama.cpp/build/bin`, matching where the source tree was relocated during the build.
- **Restart policy:** `Restart=always` with `RestartSec=1`.
- **User unit:** No `User=` is set, and the `[Install]` target is `default.target`, because the unit is installed as a systemd user unit.
- **Linger:** `loginctl enable-linger` is set for the `ai` user so the user's systemd instance, and this service, keep running with no active login session.

**Previous configuration:** The first version of the unit bound to the LAN address `10.10.0.5` and used `--models-dir /home/ai/models/` with fixed `-t 4 -c 28762` flags. Threads and context size now live in the preset file.

---

See [[Homelab/Platform/Local-AI-VM/Open-webui/Open-webui-setup|Open WebUI]] for the chat front-end connected to this server. Nginx publishes Open WebUI, not `llama-server`, as `LLMs.uhhhhh` (see [[Homelab/Software/Nginx/Reverse-proxy-setup|Nginx reverse proxy setup]]).
