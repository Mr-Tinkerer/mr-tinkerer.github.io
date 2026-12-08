---
title: Wiki Refactoring Prompt Summary
description: Summary of quartz-wiki-refactoring-system-prompt.md, the system prompt that instructs an AI agent to rebuild the whole wiki using the structural rules and the writing style guide.
tags:
  - wiki
  - documentation-rules
  - ai
---

## Overview

`quartz-wiki-refactoring-system-prompt.md` is a system prompt for an AI agent, used to rebuild the wiki after its first LLM-driven migration from the old blog. It combines the other rule files into one mission with phases, red flags, and checklists. Source: [quartz-wiki-refactoring-system-prompt.md](https://github.com/Mr-Tinkerer/mr-tinkerer.github.io/blob/v5/Wiki-Rules/quartz-wiki-refactoring-system-prompt.md).

---

## Purpose

**The Problem:** The first migration left information scattered, search results with generic titles such as "overview" and "setup", domains without index pages, and inconsistent heading structure.

**The Requirement:** Rebuild the wiki so every page is uniquely searchable, navigation runs through `Index.md` files, structure and frontmatter are consistent, every page is rewritten to the style guide, and related systems are linked instead of duplicated.

**Scope:** Every page is rewritten from scratch. Reorganizing or reformatting existing text is explicitly not enough.

---

## Phases

1. **Structural Fixes:** Create the missing Platform VM and Homelab grouping `Index.md` files, rename generic titles to [[Documentation-rules-glossary#Search-Specific Title|search-specific]] ones, and give every content page at least two headings.
2. **Content Rewrite:** For each page, apply the [[Technical-wiki-writing-style-guide-summary|style guide]] and the [[Quartz-docs-rules-summary|Quartz docs rules]], complete the frontmatter, cross-link related pages, and save it in the correct folder.
3. **Verification:** Check index files, glossaries, cumulative prerequisites, duplicates, titles, headings, empty folders, and that every wikilink resolves.

---

## Conflict Resolution

**Precedence:** When structural rules conflict, the prompt ranks them `post-write-tweak-overview.md`, then `quartz-docs-rules.md`, then `quartz-docs-rules-new-entries.md`, then `homelab-platform-buckets-rule.md`. See [[Documentation-rules-overview#Order of Precedence|order of precedence]].

**Traceability:** Historical context that explains a decision or failure is kept, AI authorship notes are kept, and wikilinks are updated whenever a page is renamed or moved.

---

## Red Flags

The prompt lists actions the agent must not take: reorganizing without rewriting, copying existing text, skipping pages, keeping generic titles, leaving out `Index.md` files, assuming existing content is correct, and ignoring the style guide or the rules.

---

## Outdated References

**Missing Files:** The prompt requires `quartz-docs-rules-new-entries.md` and `homelab-platform-buckets-rule.md`, which are not in `Wiki-Rules/`.

**Old Paths:** All file paths use the former `Wiki Rules/` folder name instead of `Wiki-Rules/`.

**Voice:** Its writing standards ask for first person, which the style guide prohibits.

See [[Documentation-rules-overview#Known Conflicts|known conflicts]].
