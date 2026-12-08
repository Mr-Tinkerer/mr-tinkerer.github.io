---
title: Open WebUI Glossary (Laptop)
description: Terms used across the Open WebUI bucket on the Gigabyte Gaming A16 laptop.
tags:
  - glossary
  - Open-WebUI
---

## Overview

Terms used across the laptop's Open WebUI bucket. The canonical definition of Open WebUI itself is in the [[Homelab/Platform/Local-AI-VM/Open-webui/Open-webui-glossary#Open WebUI|Local-AI VM Open WebUI Glossary]].

---

## Task Model

The model Open WebUI uses for background tasks: generating chat titles, tags, follow-up questions, search queries, and autocomplete suggestions. It is set separately from the chat model under **Admin Settings → Interface**, with one field for local (Ollama) backends and one for external (OpenAI-compatible) connections. Pointing it at a small model keeps these short requests from loading or occupying a large chat model; the laptop uses Gemma 3 1B.

See [Open WebUI documentation](https://docs.openwebui.com/).

## Connection Provider

An advanced option on an OpenAI-compatible connection that identifies the backend software behind the endpoint, such as `llama.cpp`. Open WebUI uses it to apply backend-specific behavior to a connection that otherwise looks like a generic OpenAI API. The laptop's `llama-server` connection is set to `llama.cpp`.

See [Open WebUI documentation](https://docs.openwebui.com/).

## Filter Function

An Open WebUI plugin type written in Python that can modify a request before it reaches the model (`inlet`) and the response after it returns (`outlet`). Filters are enabled per model or, with the **Global** toggle, for every model. The token usage display is a filter that appends usage figures to each response.

See [Open WebUI functions (official docs)](https://docs.openwebui.com/features/plugin/functions/).
