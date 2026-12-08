---
title: Telegram Quiz Bot Overview on Local-AI VM
description: Design, features, Telegram commands, scheduling, and limitations of the Python Telegram bot that quizzes on Obsidian school notes using a local llama.cpp model on the Local-AI VM.
tags:
  - Homelab
  - Local-AI-VM
  - Quiz-bot
  - Telegram
  - llama.cpp
---

## Overview

The quiz bot is a Python script on the Local-AI VM that sends free-response questions about Obsidian school notes over Telegram and grades the replies. A local `llama-server` model writes and grades every question; Telegram only carries the messages.

---

## Purpose and Background

The bot replaces the original goal of the [[Homelab/Platform/Local-AI-VM/LightRAG/Index|LightRAG stack]]: an agent that quizzes on school notes. Indexing the Obsidian vault's Markdown and images into a RAG server while keeping links intact added complexity that the task does not need. Reading a raw note file directly into the prompt gives the model the same material, so LightRAG was archived.

**Model:** The `Quizzer` preset (Qwen3.5-2B, Q4_K_M, `ctx-size=32768`) in the Local-AI VM [presets.ini](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Homelab/Local-AI%20VM/Service/presets.ini).

**Isolation:** The model has no tools and no file access. The script reads the note and puts its text into the prompt.

---

## Question and Grading Flow

1. **Pick a Note:** The script picks a random `Level N` folder, then a random course folder inside it, then a random `.md` note.
2. **Write the Question:** The note text goes into the prompt at `temperature=0.8`. The model returns a question and a reference answer as JSON. Only the question is sent to Telegram.
3. **Grade the Reply:** The reply, question, and reference answer go to the model at `temperature=0.1`. The model returns an explanation and a verdict, and the script appends the reference answer.

**Structured output:** Every request uses `response_format` with a strict [[Telegram-quiz-bot-glossary#JSON Schema Constrained Output|JSON schema]], so `llama-server` forces the model's reply into the expected fields. The grading schema places `explanation` before `verdict`, so the model writes its reasoning before choosing a verdict.

**Verdicts:** `Correct`, `Partly correct`, or `Incorrect`, with a one- or two-sentence explanation. The reference answer is always shown so a wrong verdict is visible.

---

## Note Selection Rules

**Level weighting:** The highest-numbered `Level N` folder is chosen 80% of the time (`CURRENT_LEVEL_CHANCE = 0.8`); older levels share the remaining 20%. Levels sort numerically, so `Level 10` ranks above `Level 9`.

**Size filter:** Notes of 1 KB or less (`MIN_NOTE_BYTES = 1024`) are skipped as near-empty.

**Excerpt length:** Notes longer than 6000 characters (`NOTE_CHARS`) are cut to a random 6000-character slice, which bounds prompt processing time on the CPU-only VM.

**Question filter:** The script rejects and regenerates a question when it:

- exceeds 25 words (`MAX_QUESTION_WORDS`);
- starts with a yes/no verb (`is`, `are`, `does`, `can`, and similar);
- contains the reference answer;
- matches `BAD_WORDING`, such as `which of the following`, `the provided note`, or a section number.

The small model ignores prompt instructions against these phrasings, so the checks are enforced in code. Each note gets two attempts, and up to three notes are tried before the attempt fails.

---

## Scheduling

**Interval:** The next question is due at the send time of the previous question plus the gap (`DEFAULT_FREQUENCY = 60` minutes).

**Quiz hours:** Timed questions run from 09:00 to 21:59 local time (`QUIZ_HOURS = range(9, 22)`). A question due outside that window moves to 09:00, unless the time was set explicitly with `/set`.

**Unanswered questions:** An open question stays active until the next one is sent; the new message shows the previous answer first.

**Failures:** A failed timed question is retried after 10 minutes (`RETRY_DELAY`).

**Persistence:** The services run as systemd user units with [[Telegram-quiz-bot-glossary#User Linger|linger]] enabled. The paired chat, the schedule, the gap, the open question, and the Telegram update offset are stored in `~/quiz/state.json` and survive restarts.

---

## Telegram Commands

| Command | Effect |
|---|---|
| `/quiz` or `/next` | Ask a question now and restart the timer from it |
| `/set 14:30`, `/set 2:30pm`, `/set 2pm` | Set the time of the next question; a time already past means tomorrow |
| `/freq 5m`, `/freq 2h`, `/freq 1h30m`, `/freq 90` | Set the gap between questions, from 1 minute to 7 days; a bare number is minutes |
| `/skip` | Show the answer and drop the open question |
| `/help` | List the commands |

Any other text while a question is open is treated as the answer.

---

## Privacy and Security

**Pairing:** On start, an unpaired bot logs a one-time [[Telegram-quiz-bot-glossary#Pairing Code|pairing code]]. Only a private chat that sends `/start <code>` is paired; messages from every other chat are ignored.

**Token:** The [[Telegram-quiz-bot-glossary#Bot Token|bot token]] is read from `~/quiz/token`, a separate `0600` file, and is kept out of error logs.

**No inbound port:** The bot receives messages through [[Telegram-quiz-bot-glossary#Long Polling|long polling]], so the VM needs no webhook or port exposed to the internet.

**Data exposure:** The script only reads the notes. Questions, answers, and replies do pass through Telegram's servers.

**Model endpoint:** The script calls `llama-server` on `127.0.0.1:9931`, which listens on loopback only. See [[Homelab/Platform/Local-AI-VM/Llama.cpp/LLM Services Configuration and API Setup on Local-AI VM (Fedora)#Localhost-Only Binding|localhost-only binding]].

---

## Limitations

**Latency:** On the 4-core, 8 GB Local-AI VM, writing a question takes from a few seconds to about two minutes, depending on whether the model must load first. The HTTP timeout to `llama-server` is 900 seconds for this reason.

**Blocking:** The bot handles one thing at a time. Messages sent while it is writing or grading are processed afterwards.

**Short gaps:** With a very short `/freq`, a new question can replace the open one before it is answered.

**Model quality:** A 2B model can write weak questions, produce wrong reference answers, or grade unevenly. Showing the reference answer with every verdict makes these errors visible.

---

## Related Pages

- [[Telegram-quiz-bot-installation|Telegram quiz bot installation]]
- [[Telegram-quiz-bot-glossary|Telegram quiz bot glossary]]
- [[Homelab/Platform/Local-AI-VM/Llama.cpp/Serving-as-a-service|Llama.cpp serving as a service]]
