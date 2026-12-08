---
title: Documentation Rules Glossary
description: Terms used across the Documentation Rules bucket, covering vault structure, linking, clarification questions, and the writing style.
tags:
  - wiki
  - documentation-rules
  - glossary
---

## Overview

This page documents terms used across the Documentation Rules bucket.

---

## Domain

A top-level folder in this vault that represents a broad project or context, such as `Homelab/`, `Daily-driver-laptop/`, or `Wiki/`. A domain is an organizational container, not a subject: it holds exactly one `Index.md` that links every bucket inside it, and its buckets follow the one-subject rule. `Generic-Info/` is a special domain for material shared by several domains. See [[Quartz-docs-rules-summary#Domains and Indexes (§4, §4a)|domains and indexes]].

## Bucket

A folder inside a [[#Domain|domain]] that covers one concrete item, OS, service, or tool, or one cross-cutting convention for a Logical bucket. A bucket holds that subject's pages and exactly one glossary, and it has no `Index.md` of its own. Platform VM folders in `Homelab/` are the exception: each VM gets an `Index.md` that links its OS and service buckets. See [[Quartz-docs-rules-summary#Hardware, Software, and Logical Buckets (§3)|Hardware, Software, and Logical buckets]].

## Sequence Folder

A subfolder inside a bucket that holds pages meant to be read in order, named after the workflow, such as `Installation/` or `GPU-Passthrough/`. Its pages use `Pt 1,`, `Pt 2,` filename prefixes so they sort in reading order, and each lists [[#Cumulative Prerequisites|cumulative prerequisites]]. A sequence folder is not a bucket, and it is never used only to tidy a flat collection of independent pages.

## Cumulative Prerequisites

A `Prerequisites` section on every page of a sequence that links all earlier steps, not only the previous one. A reader who lands on `Pt 4` from search can then see everything that must already be done. `Pt 1` states `None — this is the first step.`

## Search-Specific Title

A `title` and filename that identify the page's subject without any folder context, such as `Nextcloud Glossary` instead of `Glossary`. Quartz search and the file explorer show bare titles, so a vault with many glossaries or installation pages becomes unusable without this rule. The test is: "If I searched for this title in a search bar with no folder context, would I know which entry it is?"

## Wikilink

An Obsidian link between vault pages, written `[[Page-name]]`, `[[Page-name#Heading]]`, or `[[Page-name|display text]]`. Quartz turns wikilinks into site links and uses them to build backlinks and the graph view. A bare page name only resolves when exactly one page in the vault has that name, so links to names shared by several pages need the full folder path. See [Obsidian: internal links](https://help.obsidian.md/links).

## Transclusion

A [[#Wikilink|wikilink]] prefixed with `!`, such as `![[Page-name#Heading]]`, that embeds another page, section, or image in place instead of linking to it. The rules use it to show a canonical glossary definition in several buckets without copying the text, and to embed every kept image. See [Obsidian: embed files](https://help.obsidian.md/embeds).

## Migration Q&A File

`Migration Q&A.json`, a list of open clarification questions recorded while content is migrated or added. Each question has an `id`, a `type` (such as `missing-file` or `ambiguous-reference`), the `question`, its `context`, the `related` pages, and an `answer` that starts as `null`. An answered question is folded into the affected pages and removed, and the file is deleted when it is empty, so its absence means nothing is pending.

## Flagged Concern

A question in the [[#Migration Q&A File|Migration Q&A file]] that asks the author to confirm something that looks like a security problem or a mistake in the source, such as a plaintext secret, disabled certificate verification, or an overly permissive allow-list. It is raised even when the migration is otherwise unambiguous, and the issue is never silently fixed or ignored.

## Blended Authority

The style guide's name for its target prose style. It combines Arch Wiki precision (declarative tone, dense technical sentences, exact identifiers) with the Minecraft Wiki's explanatory structure (labeled sub-points, mechanism over symptom, explicit isolation). See [ArchWiki: Help:Style](https://wiki.archlinux.org/title/Help:Style).

## Bold Lead-In Label

A bold phrase followed by a colon that opens a paragraph and names the one fact or mechanism it covers, such as `**Error State:**` or `**Mechanism:**`. The style guide treats it as the main structural device of a section that contains several distinct facts.

## Callout

An Obsidian block, written `> [!warning] **Title**` followed by `> body` lines, that Quartz renders as a highlighted box. The style guide reserves the `warning` callout for caveats that cause failure if ignored, and forbids callouts used only for emphasis. See [Obsidian: callouts](https://help.obsidian.md/callouts).
