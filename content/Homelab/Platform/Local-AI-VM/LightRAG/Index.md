---
title: LightRAG and Docling RAG Stack Overview
description: Overview of the LightRAG and Docling self-hosted RAG stack on the Local-AI-VM Fedora platform.
tags:
  - LightRAG
  - Docling
  - homelab
  - fedora
  - rag
  - overview
---

## Overview

This page documents the LightRAG and Docling self-hosted RAG stack deployed on the Local-AI-VM Fedora platform. The stack uses LightRAG as the RAG server, docling-serve as the document parser, and three local llama.cpp model roles served through a single router.

**Status: archived.** The original goal of the stack was an agent that quizzes on the Obsidian school notes. Ingesting the vault's Markdown and images while keeping their links intact was more work than the goal required, and reading raw note files directly serves it equally well, so the stack is disabled. Its files moved to [Project-Dump/Archives/RAG](https://github.com/Mr-Tinkerer/Project-Dump/tree/main/Archives/RAG), and the quiz goal is now served by the [[Homelab/Platform/Local-AI-VM/Quiz-bot/Telegram-quiz-bot-overview|Telegram quiz bot]].

---

## Documentation

See [[LightRAG and Docling Self-Hosted RAG Stack|LightRAG and Docling RAG Stack]] for comprehensive documentation covering:

- Era timeline and deployment history
- Hardware and repository layout
- Deployed stack configuration (Quadlet, containers, presets)
- Docling parsing (90% full-bleed filter fix)
- LightRAG parser routing and the `!` option
- JSON extraction and hallucination prevention
- Entity deduplication pipeline
- Decision-model benchmark for entity merge
- Auth, API keys, and Podman deployment
- Known discrepancies and open items

For Podman Compose deployment information (historical reference), see [[Homelab/Platform/Local-AI-VM/LightRAG/LightRAG-Podman-Compose|Podman Compose]].

---

## Related Documentation

- [[Homelab/Platform/Local-AI-VM/Llama.cpp|Llama.cpp on Local-AI-VM Overview]] - Main Llama.cpp documentation
- [[Homelab/Platform/Local-AI-VM/LightRAG/LightRAG-Glossary|LightRAG Glossary]] - LightRAG-specific terms
