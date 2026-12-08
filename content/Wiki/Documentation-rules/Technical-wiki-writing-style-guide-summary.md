---
title: Technical Wiki Writing Style Guide Summary
description: Summary of the Technical Wiki Writing Style Guide, which defines the blended Arch Wiki and Minecraft Wiki prose style, its absolute prohibitions, section templates, and sentence rules.
tags:
  - wiki
  - documentation-rules
  - style
---

## Overview

The Technical Wiki Writing Style Guide defines how every page in this vault is written. It is a self-contained specification meant to let an AI agent rewrite any raw entry into the target style. Source: [Technical Wiki Writing Style Guide.md](https://github.com/Mr-Tinkerer/mr-tinkerer.github.io/blob/v5/Wiki-Rules/Technical%20Wiki%20Writing%20Style%20Guide.md).

---

## Blended Style

The target is [[Documentation-rules-glossary#Blended Authority|blended authority]]: two reference styles combined.

**From the Arch Wiki:** Declarative, encyclopedic tone; every sentence carries technical information; exact names of daemons, packages, parameters, and error codes; competence assumed; paragraphs of two to four sentences.

**From the Minecraft Wiki:** [[Documentation-rules-glossary#Bold Lead-In Label|Bold lead-in labels]] that isolate one fact each; mechanism explained over symptom; explicit isolation of what was ruled out and how.

---

## Absolute Prohibitions

Violating any of these invalidates the entry:

1. **No emojis**, anywhere, including headings and tables.
2. **No em dashes or en dashes** as punctuation. Commas, periods, semicolons, and colons replace them.
3. **No first-person narration** (I, me, my, we, our, us), and no second-person substitute ("you will find").
4. **No narrative of discovery:** time spent, searches made, and people or tools consulted are omitted. An abandoned attempt stays only when its failure is technically relevant.
5. **No metaphors, similes, or clichés.**
6. **No "not just X, but also Y" constructions.**
7. **No filler**, such as "in conclusion" or "it is important to note".
8. **No source footers**, such as "Source: ..." or "Adapted from ..." at the end of a page.

**Conflict:** Rule 3 contradicts the first-person requirement in `quartz-docs-rules.md` §12. See [[Documentation-rules-overview#First-Person Voice|known conflicts]].

---

## Section Templates

### Troubleshooting Entry

`Overview` → `Observed Issue` → `Root Cause Analysis` → `Solution & Implementation Steps` → `Verification` → optional `Caveats`.

**Observed Issue:** A failure description, plus **Error State** (the exact error string) and **Isolation** (what was ruled out, and how).

**Root Cause Analysis:** **Mechanism**, **The Problem**, and **The Requirement**, one to three sentences each.

**Solution:** A short description, then numbered steps that each start with a bold imperative label and include a code block where needed. Only the final solution's commands are included.

**Caveats:** A `> [!warning]` [[Documentation-rules-glossary#Callout|callout]] only when ignoring the caveat causes failure; minor notes use a bold `**Note:**` paragraph.

### Series Entry

`Prerequisites` → `Overview` → body sections → `Next Step`. Prerequisites that are earlier steps go before the Overview; prerequisites that are tools or access go after it.

### Headings

One H1 per page, H2 for major sections, and H3 only when a section covers more than one topic. Levels are never skipped.

---

## Sentence Rules

**Subject:** The system, component, or procedure, never the author.

**Mood:** Imperative for procedures ("Run the command"), declarative for descriptions ("The daemon requires...").

**Length:** Under 30 words where possible.

**Density:** A sentence that can be deleted without losing technical content is deleted.

**Cause and Effect:** Every stated behavior includes its cause.

**Evidence:** Every significant claim is backed by an example, parameter, or error string, with identifiers in inline code.

---

## Formatting Rules

**Internal Links:** Always `[[wikilinks]]`, never Markdown URLs to internal pages.

**Tables:** Only for three or more items compared across two or more attributes.

**Images:** Existing embeds and italic captions are preserved. The guide adds no images.

**Frontmatter:** `title` and `tags` are kept; `description` is updated when it is narrative or inaccurate.

---

## Final Checklist

The guide ends with a 20-item checklist that repeats the prohibitions, the section requirements, and the link and evidence rules. Every rewritten entry must pass all 20 items.
