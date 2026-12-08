---
title: Documentation Rules Overview
description: The four rule files that govern how this vault is organized and written, their scope, the order of precedence between them, and the known conflicts between them.
tags:
  - wiki
  - documentation-rules
---

## Overview

Four Markdown files in the site repository's `Wiki-Rules/` folder define how every page in this vault is structured, named, and written. This page lists each file, its scope, and the precedence used when two of them disagree.

---

## Rule Files

| File | Scope | Summary page |
|---|---|---|
| [quartz-docs-rules.md](https://github.com/Mr-Tinkerer/mr-tinkerer.github.io/blob/v5/Wiki-Rules/quartz-docs-rules.md) | Vault structure: domains, buckets, glossaries, sequences, images, naming, file references, clarification questions | [[Quartz-docs-rules-summary]] |
| [post-write-tweak-overview.md](https://github.com/Mr-Tinkerer/mr-tinkerer.github.io/blob/v5/Wiki-Rules/post-write-tweak-overview.md) | Corrections found after the first rewrite: index files, search-specific titles, heading minimums, depth limits | [[Post-write-tweak-rules-summary]] |
| [Technical Wiki Writing Style Guide.md](https://github.com/Mr-Tinkerer/mr-tinkerer.github.io/blob/v5/Wiki-Rules/Technical%20Wiki%20Writing%20Style%20Guide.md) | Prose: tone, prohibited constructions, section templates, sentence rules | [[Technical-wiki-writing-style-guide-summary]] |
| [quartz-wiki-refactoring-system-prompt.md](https://github.com/Mr-Tinkerer/mr-tinkerer.github.io/blob/v5/Wiki-Rules/quartz-wiki-refactoring-system-prompt.md) | The prompt given to an AI agent to rebuild the whole wiki using the other three files | [[Wiki-refactoring-prompt-summary]] |

**Audience:** The files are written as instructions for an AI agent (Claude Code) that migrates, rewrites, or adds wiki content. They are also the reference for checking any page by hand.

**Location:** `Wiki-Rules/` sits at the repository root, outside `content/`, so Quartz does not publish the raw files. These summary pages are the published copy.

---

## Order of Precedence

The [[Wiki-refactoring-prompt-summary|refactoring prompt]] resolves conflicts between structural rules in this order:

1. `post-write-tweak-overview.md`, as the newest and most specific file.
2. `quartz-docs-rules.md`, as the core rule set.
3. `quartz-docs-rules-new-entries.md`, for additions to the existing wiki.
4. `homelab-platform-buckets-rule.md`, for the Homelab Platform VM convention.

**Style guide:** The style guide sits outside this list. It governs prose only, and its own precedence section gives the blended style absolute priority within the guide.

---

## Known Conflicts

### First-Person Voice

**The Problem:** `quartz-docs-rules.md` §12 and the refactoring prompt require first person ("I chose X because..."). The style guide §2.3 prohibits first-person pronouns and requires imperative or declarative mood.

**Current Practice:** This bucket, and the pages added with it, use the style guide's declarative, no-first-person voice. Older pages mix both voices.

### Referenced Files Not in `Wiki-Rules/`

**The Problem:** The refactoring prompt lists `quartz-docs-rules-new-entries.md` and `homelab-platform-buckets-rule.md` as required references, and gives their paths under `Wiki Rules/` (with a space). Neither file is in `Wiki-Rules/`.

**Where They Are:** Older copies remain in [Project-Dump/Wiki](https://github.com/Mr-Tinkerer/Project-Dump/tree/main/Wiki). The Platform VM convention from `homelab-platform-buckets-rule.md` is restated in [[Post-write-tweak-rules-summary#Platform VM Structure|the post-write tweaks]].

---

## Related Pages

- [[Documentation-rules-glossary|Documentation Rules Glossary]]
- [[Quartz-gotchas|Quartz Gotchas]], for site build issues that are not rule violations.
