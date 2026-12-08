---
title: Telegram Quiz Bot Glossary
description: Terms used across the Telegram quiz bot bucket on the Local-AI VM.
tags:
  - glossary
  - Quiz-bot
---

## Overview

This page documents terms used across the Telegram quiz bot bucket.

---

## Bot Token

The secret string that Telegram's @BotFather issues when a bot is created with `/newbot`. Every Bot API request includes it in the URL (`https://api.telegram.org/bot<token>/<method>`), so anyone holding it can read the bot's messages and send messages as the bot. The quiz bot reads it from `~/quiz/token`, a separate owner-only file, and keeps it out of logs. See [Telegram Bot API: authorizing your bot](https://core.telegram.org/bots/api#authorizing-your-bot).

## Long Polling

A way of receiving Telegram updates without a public webhook. The bot calls `getUpdates` with a `timeout`, and Telegram holds the request open until a message arrives or the timeout expires. The quiz bot uses it because the Local-AI VM has no inbound port exposed to the internet; it caps the wait at the time left until the next scheduled question so timed questions start on schedule. See [Telegram Bot API: getUpdates](https://core.telegram.org/bots/api#getupdates).

## JSON Schema Constrained Output

A `llama-server` feature, requested through the OpenAI-compatible `response_format: {"type": "json_schema", ...}` field, that converts a JSON schema into a grammar and restricts sampling so the model can only produce matching JSON. The quiz bot uses it so a small 2B model always returns exactly `question` and `answer` when writing, and `explanation` and an enumerated `verdict` when grading, without fragile text parsing. See [llama.cpp server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md).

## Pairing Code

A random six-character hex code (`secrets.token_hex(3)`) that the quiz bot writes to its journal at startup while no chat is paired. The first private chat that sends `/start <code>` becomes the only chat the bot answers. It prevents strangers who discover the bot's username from using it. The code changes on every restart until pairing succeeds.

## User Linger

A systemd-logind setting, enabled with `loginctl enable-linger <user>`, that starts a user's systemd instance at boot and keeps it running with no login session. Both `llama-server.service` and `quizbot.service` are user units, so without linger they would stop when the `ai` user logs out of the headless VM. See [loginctl(1)](https://www.freedesktop.org/software/systemd/man/latest/loginctl.html).
