---
title: Post-Write Tweak Rules Summary
description: Summary of post-write-tweak-overview.md, the corrections added after the first wiki rewrite for index files, search-specific titles, heading minimums, Platform VM structure, and directory depth.
tags:
  - wiki
  - documentation-rules
---

## Overview

`post-write-tweak-overview.md` collects the problems found after the first rewrite of the wiki and the rules added to fix them. It has the highest precedence of the structural rule files. Source: [post-write-tweak-overview.md](https://github.com/Mr-Tinkerer/mr-tinkerer.github.io/blob/v5/Wiki-Rules/post-write-tweak-overview.md).

---

## Critical Fixes

### Index Files for Platform VMs and Top-Level Groupings

**The Problem:** The Platform VM folders and the Homelab `Hardware/`, `Software/`, `Logical/`, and `Platform/` folders had content but no navigation page.

**The Rule:** Each of those folders gets exactly one `Index.md`. A top-level grouping index has an introduction, one `#` heading per bucket type, and a flat bullet list of buckets with no nested subheadings.

### Generic Page Titles

**The Problem:** Titles such as `Overview`, `Setup`, and `Installation` are not identifiable in search results.

**The Rule:** Rename to a [[Documentation-rules-glossary#Search-Specific Title|search-specific title]], such as `Nextcloud Installation` instead of `Installation`. Index files also need specific titles, such as `Homelab Index` or `Productivity-VM Overview`.

### Heading Minimum

**The Rule:** Every content page has at least two headings, with `---` between major sections. The expected flow is introduction, main content, then troubleshooting or notes.

---

## Structural Standards

### Platform VM Structure

**Layout:** Each Platform VM folder holds one OS bucket for its guest OS (for example `Debian/`) and one bucket per service running on it (for example `Nextcloud/`).

**VM Index:** Each VM's `Index.md` states the VM's role, links the guest OS bucket and every service bucket, and covers service dependencies, performance considerations, and future expansion.

**Growing Services:** A service with many pages may add sequence subfolders such as `Installation/`. OS buckets stay flat unless the OS has major subsystems.

### Naming Convention for Distributions

**The Rule:** One case convention is used for Linux distribution folders throughout the vault. The file recommends lowercase (`debian/`, `fedora/`), but the vault currently uses capitalized names (`Debian/`, `Fedora/`, `Opensuse/`).

### Directory Depth Limit

**The Rule:** The maximum depth is four levels, for example `Platform/Productivity-VM/Nextcloud/Installation/`. Simple services do not get subfolders. A bucket with more than three files may be split into subfolders.

---

## Content Standards

**Frontmatter:** Every content page has a specific `title`, a required `description`, and `tags`.

**Prerequisites:** Every page in a sequence links all earlier steps, not only the previous one. See [[Documentation-rules-glossary#Cumulative Prerequisites|cumulative prerequisites]].

---

## New Rule Sections

The file proposes three sections for the main rule set:

- **§21 Directory Structure Standards:** index requirements for top-level groupings and Platform VMs, and the separation of OS and service buckets.
- **§22 Index.md Requirements:** required content for domain indexes and VM indexes, with a verification checklist.
- **§23 Directory Depth Limits:** the four-level maximum.

**Note:** These sections are not yet merged into `quartz-docs-rules.md`; they apply from this file.

---

## Verification Checklist

Before finalizing a change, the file requires checking that every domain, grouping folder, and Platform VM has its `Index.md`, every bucket has a glossary, every title is search-specific, every page has two or more headings, no folder is empty, every kept image is in the shared folder, every wikilink resolves, and every open question is recorded.
