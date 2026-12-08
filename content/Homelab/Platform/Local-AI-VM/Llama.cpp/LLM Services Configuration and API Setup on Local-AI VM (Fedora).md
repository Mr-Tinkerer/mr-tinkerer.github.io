---
title: LLM Services Configuration and API Setup on Local-AI VM (Fedora)
description: Unified llama-server router services on the Local-AI VM and the daily-driver laptop, their localhost-only binding, and the removal of llama-server API keys.
tags:
  - Homelab
  - LLM
  - llama-server
  - API
---

## Overview

Both llama.cpp hosts, the Local-AI VM (Dell OptiPlex) and the [[Daily-driver-laptop/Index|daily-driver laptop]], run `llama-server` in router mode from one systemd user unit and one preset file each. Both servers listen on `127.0.0.1` only and run without an API key.

---

## Unified llama-server Services

Each machine runs a single `llama-server` router instead of one service per model. The router loads models on demand from a [[Homelab/Platform/Local-AI-VM/Llama.cpp/Llama-cpp-glossary|preset file]], so every model is addressed through the same port (`9931`) by its preset name.

**Service units:**

- [Local-AI VM llama-server.service](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Homelab/Local-AI%20VM/Service/llama-server.service)
- [Daily-driver laptop llama-server.service](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Daily%20Driver%20Laptop/Local%20AI/Services/llama-server.service)

**Preset files:**

- [Local-AI VM presets.ini](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Homelab/Local-AI%20VM/Service/presets.ini)
- [Daily-driver laptop presets.ini](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Daily%20Driver%20Laptop/Local%20AI/presets.ini)

The laptop's preset tiers and context sizes are documented in [[Daily-driver-laptop/Llama.cpp/Local-AI-Model-Presets-and-Context-Tuning|Local AI model presets and context tuning]]. The Local-AI VM unit is described in [[Homelab/Platform/Local-AI-VM/Llama.cpp/Serving-as-a-service|Llama.cpp serving as a service]].

---

## Localhost-Only Binding

Both units pass `--host 127.0.0.1`, so neither server accepts connections from the LAN or Tailscale.

**Local-AI VM:** Every client runs on the VM itself. Open WebUI uses `Network=host` and reaches the server on `127.0.0.1:9931`, and the [[Homelab/Platform/Local-AI-VM/Quiz-bot/Telegram-quiz-bot-overview|Telegram quiz bot]] calls `http://127.0.0.1:9931/v1/chat/completions`.

**Daily-driver laptop:** The laptop previously also listened on its LAN address (`--host 127.0.0.1,10.10.0.11`) so it could temporarily take inference work off the Local-AI VM for the LightRAG stack. With [[Homelab/Platform/Local-AI-VM/LightRAG/Index|LightRAG archived]], no remote client remains.

Browser access to the Local-AI VM goes through Open WebUI on port `8080`, which Nginx publishes as `LLMs.uhhhhh` (see [[Homelab/Software/Nginx/Reverse-proxy-setup|Nginx reverse proxy setup]]). The raw `llama-server` API is never exposed.

---

## API Keys

Both `llama-server` units run without `--api-key`. A key only protects the API from other hosts, and the localhost-only binding already prevents any remote connection.

**Previous configuration:** API keys were set on both servers while the laptop served the LightRAG stack over the LAN, and LightRAG's `.env` carried the matching key. That configuration, including LightRAG's own account and API key settings, is documented in [[Homelab/Platform/Local-AI-VM/LightRAG/Auth-and-API-Keys|LightRAG auth and API keys]]. The archived files are in [Project-Dump/Archives/RAG](https://github.com/Mr-Tinkerer/Project-Dump/tree/main/Archives/RAG).

> [!warning] **Caveat: Re-exposing the API**
> Binding either server to a LAN or Tailscale address again makes the unauthenticated API reachable by every device on that network. Add `--api-key` back to the unit before changing `--host`.

---

## Verification

On either machine, confirm the server listens only on the loopback address:

```bash
ss -tlnp | grep 9931
```

The listening address must be `127.0.0.1:9931`. A request from another host to port `9931` must be refused.
