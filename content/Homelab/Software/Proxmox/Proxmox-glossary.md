---
title: Proxmox Glossary
description: Terms used across the Proxmox bucket.
tags:
  - glossary
---

## Overview

This page documents terms used across the Proxmox bucket.

## Proxmox VE

A Debian-based type-1 hypervisor with a web management UI. It runs all of the home lab's VMs.

See [Proxmox VE (official site)](https://www.proxmox.com/en/proxmox-virtual-environment/overview).

## Enterprise Repository

Proxmox's default-enabled package repository, intended for customers with a paid support subscription. Without a subscription key, leaving it enabled just produces update warnings every time updates are checked — it's disabled in favor of the `No-Subscription` repository instead.

See [Proxmox package repositories (official docs)](https://pve.proxmox.com/wiki/Package_Repositories).

## LXC

Linux Containers — an OS-level virtualization method where containers share the host's kernel instead of each running their own, unlike a full VM. Proxmox supports LXC containers alongside full VMs; they're lighter-weight and start faster, at the cost of being restricted to the same kernel as the host. This makes GPU passthrough comparatively simple — no IOMMU/PCI passthrough is needed, just bind-mounting the right device nodes.

See [Linux Containers (official site)](https://linuxcontainers.org/).

## Backup Job

A scheduled task under **Datacenter → Backup** that runs `vzdump` against a set of guests and writes the result to a chosen storage entry. The home lab's backup job targets the `PBS` storage every six hours (`0/6:00`) and uses an exclusion list, so any newly created guest is backed up without editing the job.

See [Proxmox VE backup and restore (official docs)](https://pve.proxmox.com/wiki/Backup_and_Restore).

## Snapshot Backup Mode

A `vzdump` mode that backs up a running guest without stopping it. For VMs, QEMU tracks writes during the backup so the result is consistent with the moment the backup started; with the QEMU guest agent installed, the guest's filesystems are also frozen briefly for a cleaner state. The alternatives, `Suspend` and `Stop`, trade downtime for consistency.

See [Proxmox VE backup modes (official docs)](https://pve.proxmox.com/wiki/Backup_and_Restore#_backup_modes).
