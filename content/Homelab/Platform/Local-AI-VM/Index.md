---
title: Local-AI-VM Overview
description: Overview of the Local-AI VM, its role in the home lab, and the AI services it hosts.
tags:
  - Homelab
  - Platform
  - Local-AI-VM
---

## Overview

This page documents the Local-AI VM, its role in the home lab, and the AI services it hosts.

---

## Local-AI VM Role and Purpose

The Local-AI VM provides a dedicated Fedora-based platform for local AI inference and related services. It runs on Proxmox as a LXC container optimized for CPU-based machine learning workloads without GPU passthrough.

---

## Guest OS

The VM runs Fedora as its guest operating system, configured with CPU pinning and virtual CPU type optimization for inference workloads. See [[Homelab/Platform/Local-AI-VM/Fedora|Fedora]] for OS-level details, including CPU configuration and system tuning.

---

## Hosted Services

### Llama.cpp

Local LLM inference engine serving various large language models with CPU-optimized compilation for maximum performance without GPU acceleration.

- [[Homelab/Platform/Local-AI-VM/Llama-cpp|Llama.cpp]]

### Open-WebUI

Read-only instance of Open-WebUI that syncs chat history from the primary Daily Driver Laptop instance. This VM serves as a backup read-only copy for accessing chat logs when the laptop is unavailable.

- [[Homelab/Platform/Local-AI-VM/Open-webui|Open-WebUI (Read-Only Instance)]]

### SearXNG

Privacy-focused metasearch engine that aggregates results from multiple search providers.

- [[Homelab/Platform/Local-AI-VM/Searxng|SearXNG]]

### Telegram Quiz Bot

Python script that quizzes on Obsidian school notes over Telegram, using the `Quizzer` preset on the local `llama-server`. It replaces the quiz-agent goal of the archived LightRAG stack.

- [[Homelab/Platform/Local-AI-VM/Quiz-bot/Telegram-quiz-bot-glossary|Telegram Quiz Bot Glossary]]
- [[Homelab/Platform/Local-AI-VM/Quiz-bot/Telegram-quiz-bot-overview|Telegram Quiz Bot Overview]]
- [[Homelab/Platform/Local-AI-VM/Quiz-bot/Telegram-quiz-bot-installation|Telegram Quiz Bot Installation]]

### LightRAG (Archived)

Self-hosted LightRAG and Docling RAG stack. Archived because the quiz bot reads raw note files directly; the files are kept in [Project-Dump/Archives/RAG](https://github.com/Mr-Tinkerer/Project-Dump/tree/main/Archives/RAG).

- [[Homelab/Platform/Local-AI-VM/LightRAG/Index|LightRAG]]

---

## Service Dependencies

All services run as Podman containers on Fedora, following the Podman over Docker architecture. Services communicate via a shared Podman network.

Llama.cpp serves as the primary inference engine, with Open-WebUI providing the user interface and SearXNG offering search capabilities. `llama-server` listens on `127.0.0.1:9931` only; Open-WebUI (host networking) and the quiz bot reach it over loopback. See [[Homelab/Platform/Local-AI-VM/Llama-cpp/LLM Services Configuration and API Setup on Local-AI VM (Fedora)#Localhost-Only Binding|localhost-only binding]]. The inference workload determines resource allocation priorities.

---

## Performance Considerations

The VM is configured for CPU-only inference, with llama.cpp compiled with native CPU instruction set optimization (AVX2, FMA). See [[Homelab/Platform/Local-AI-VM/Llama-cpp/Build-and-cpu-tuning|Llama.cpp Build and CPU tuning]] for build details and performance verification.

Resource allocation is tuned for inference workloads, prioritizing CPU threads over GPU capabilities. The [[Homelab/Logical/Virtual-machines/Vm-allocation|VM allocation roster]] documents resource distribution across all VMs.

---

## Future Expansion

The VM is designed to accommodate additional AI-related services as the local AI stack evolves. Current capacity supports adding 1-2 additional lightweight inference or tooling services without significant performance impact.
