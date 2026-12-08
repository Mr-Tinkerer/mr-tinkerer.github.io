---
title: Open WebUI Configuration on Gigabyte Gaming A16
description: Admin settings for the primary Open WebUI instance on the laptop, covering a small background task model, disabled extra generations, the llama.cpp connection provider, and a token usage display filter.
tags:
  - Open-WebUI
  - llama.cpp
  - gigabyte-gaming-a16
---

## Overview

Configure the primary [[Homelab/Platform/Local-AI-VM/Open-webui/Open-webui-glossary#Open WebUI|Open WebUI]] instance on the laptop to spend less inference on background work, use the llama.cpp connection preset, and show token usage per response. The instance runs as a Podman Quadlet from [open-webui.container](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Daily%20Driver%20Laptop/Local%20AI/Quadlets/open-webui.container) against the local `llama-server` router described in [[Daily-driver-laptop/Llama-cpp/Local-AI-Model-Presets-and-Context-Tuning|Local AI Model Presets and Context Tuning]].

---

## Background Task Model

**Mechanism:** Open WebUI makes extra LLM calls for [[Open-WebUI-glossary#Task Model|background tasks]] such as chat titles, tags, and follow-up suggestions. By default it uses the model selected in the chat.

**The Problem:** With a 9B chat model loaded, every title or tag request runs through the large model and competes with the chat for the GPU.

**The Requirement:** Route background tasks to Gemma 3 1B, the model kept in the laptop's library for this role.

Go to **Admin Settings → Interface** and set:

| Setting | Value |
|---|---|
| Local Task Model | `gemma-3-1b` |
| External Task Model | `gemma-3-1b` |

**Both Fields:** Open WebUI uses the local task model for local backends (Ollama) and the external task model for OpenAI-compatible connections. `llama-server` is connected as an OpenAI-compatible connection, so the external field is the one that applies to it; both are set to the same model.

---

## Disabled Generations

In **Admin Settings → Interface**, disable:

- **Follow Up Generation:** Suggested follow-up questions after each response.
- **Tags Generation:** Automatic chat tags.
- **Autocomplete Generation:** Inline completion suggestions while typing a prompt.

Each one is an additional background request per message or keystroke pause. None of them are used on this instance.

---

## llama.cpp Connection Provider

Go to **Admin Settings → Connections → OpenAI API → Manage OpenAI API Connections**, edit the `llama-server` connection, open **Advanced**, and set **Provider** to `llama.cpp`.

**Provider:** The [[Open-WebUI-glossary#Connection Provider|provider]] setting tells Open WebUI which backend dialect the OpenAI-compatible endpoint speaks, so it applies the llama.cpp-specific handling instead of assuming the OpenAI API.

---

## Token Usage Display Function

The [openwebui-token-usage-display](https://github.com/SmetDenis/openwebui-token-usage-display) project provides a [[Open-WebUI-glossary#Filter Function|filter function]] that appends token counts to each response.

1. **Open Functions:** Go to **Admin Panel → Functions** (or **Workspace → Functions**).
2. **Add a Function:** Click **+**.
3. **Paste the Code:** Copy the full contents of [usage_display.py](https://github.com/SmetDenis/openwebui-token-usage-display/blob/main/usage_display.py) into the editor.
4. **Save and Enable:** Save the function and toggle it on.
5. **Apply Globally:** Open the function's **...** menu and enable **Global**, so the filter runs on every model without being attached to each one.

---

## Verification

**Task Model:** Start a new chat with a large preset while following the router log with `journalctl --user -u llama-server -f`. The Gemma 3 1B model loads when the chat title is generated.

**Disabled Generations:** No follow-up suggestions appear under responses, and new chats receive no tags.

**Token Usage:** Each response shows the token usage line added by the filter.

---

## Related Documentation

- [[Homelab/Platform/Local-AI-VM/Open-webui/Open-WebUI on Local-AI-VM (Read-Only Instance)|Open WebUI on Local-AI-VM (Read-Only Instance)]]: The read-only copy that receives this instance's database.
- [[Daily-driver-laptop/Llama-cpp/Index|Llama.cpp on Gigabyte Gaming A16 Overview]]: The inference backend.
