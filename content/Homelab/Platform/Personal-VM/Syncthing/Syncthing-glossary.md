---
title: Syncthing Glossary
description: Terms used across the Syncthing bucket on the Personal VM.
tags:
  - glossary
  - Syncthing
---

## Overview

Terms used across the Syncthing bucket. Shared terms link to their canonical glossary: [[Homelab/Software/OpenMediaVault/OpenMediaVault-Glossary#NFS|NFS]] and [[Homelab/Logical/Containerization/Containerization-glossary#Podman Quadlet|Podman Quadlet]].

---

## Syncthing

An open-source, peer-to-peer file synchronization program. Each device runs its own instance and syncs folders directly with paired devices over an encrypted connection, with no central server. In this home lab the Personal VM instance acts as an always-on peer whose copy lives on the NAS, so shared folders survive the loss of any single client device.

See [Syncthing (official site)](https://syncthing.net/).

## Device ID

A unique identifier derived from a Syncthing instance's TLS certificate, shown as eight groups of seven characters. Two devices sync only after each has added the other's Device ID, which is how the Personal VM is paired with the other devices. The ID is displayed under **Actions → Show ID** or by clicking the **Identification** value, together with a QR code.

See [Syncthing device IDs (official docs)](https://docs.syncthing.net/dev/device-ids.html).

## Folder Label

The human-readable name of a shared folder, separate from its folder ID and its local path. Each device can store the same shared folder at a different path. On the Personal VM, each accepted folder is placed at `~/<folder label>`.

See [Syncthing folder configuration (official docs)](https://docs.syncthing.net/users/config.html#folder-element).

## Simple File Versioning

A Syncthing versioning mode that moves a file into the folder's `.stversions/` directory whenever a remote device changes or deletes it, keeping a configurable number of old copies. It applies only to changes received from other devices, not to local edits. It is enabled for the `Obsidian` folder on the Personal VM so an accidental deletion or overwrite elsewhere can be recovered.

See [Syncthing file versioning (official docs)](https://docs.syncthing.net/users/versioning.html).

## Anonymous Usage Reporting

An opt-in Syncthing telemetry feature that periodically sends anonymized statistics (version, platform, folder counts) to the Syncthing project. The first-run prompt asks whether to enable it; it is declined on the Personal VM.

See [Syncthing usage reporting (official docs)](https://docs.syncthing.net/users/security.html#usage-reporting).

## fstab

The `/etc/fstab` file lists filesystems to mount at boot, one per line: source, mount point, type, options, dump flag, and fsck order. systemd reads it to generate `.mount` units, which is why `systemctl daemon-reload` is needed after editing it. The Syncthing NFS share on the Personal VM and the PBS datastore share are both mounted from `fstab` entries.

See [fstab (Arch Wiki)](https://wiki.archlinux.org/title/Fstab).
