---
title: Proxmox Backup Server Glossary
description: Terms used across the Proxmox Backup Server (PBS) bucket on the PBS VM.
tags:
  - glossary
  - Proxmox-Backup-Server
---

## Overview

Terms used across the Proxmox Backup Server bucket. Shared terms link to their canonical glossary: [[Homelab/Software/OpenMediaVault/OpenMediaVault-Glossary#NFS|NFS]], [[Generic-Info/Libvirt/Libvirt-glossary#QEMU Guest Agent|QEMU Guest Agent]], and [[Homelab/Software/Proxmox/Proxmox-glossary#Enterprise Repository|Enterprise Repository]].

---

## Proxmox Backup Server (PBS)

A Debian-based backup appliance from Proxmox that stores VM and container backups as deduplicated, compressed chunks. In this home lab it runs as its own VM and receives backups from Proxmox VE every six hours. It is managed through a web UI on port `8007`.

See [Proxmox Backup Server documentation](https://pbs.proxmox.com/docs/).

## Datastore

A named PBS storage location that holds backup snapshots and their chunk store. The home lab uses one datastore, `pbs`, whose backing path `/mnt` is the NFS share mounted from the NAS. PVE references this name when PBS is added as storage.

See [PBS datastore documentation](https://pbs.proxmox.com/docs/storage.html).

## Chunk Store

The directory structure inside a datastore where PBS keeps deduplicated data chunks. Many backup snapshots reference the same chunks, which is why deleting a snapshot does not free space until garbage collection runs.

See [PBS technical overview](https://pbs.proxmox.com/docs/technical-overview.html).

## Prune Job

A scheduled PBS job that deletes backup snapshots that fall outside a retention policy. It removes snapshot index files only; the chunks they referenced stay on disk until garbage collection. The home lab policy keeps the last 7 snapshots plus 1 daily snapshot, pruned at `02:00`.

See [PBS prune documentation](https://pbs.proxmox.com/docs/prune-simulator/).

## Garbage Collection (GC)

A scheduled PBS job that scans the datastore for chunks no longer referenced by any snapshot and deletes them. It must run after pruning to reclaim space. The home lab GC schedule is `04:00`, after the `02:00` prune job.

See [PBS maintenance tasks](https://pbs.proxmox.com/docs/maintenance.html).

## Verification Job

A scheduled PBS job that re-reads backup chunks and checks them against their checksums to detect bit rot or a corrupted backup. With **Skip Verified** enabled, only new snapshots and snapshots last verified longer ago than **Re-Verify After** are checked, which keeps the job short on an NFS-backed datastore.

See [PBS maintenance tasks](https://pbs.proxmox.com/docs/maintenance.html).

## No-Subscription Repository

The free PBS package repository (`pbs-no-subscription`). It receives updates without a subscription key but with less validation than the Enterprise Repository. PBS enables the enterprise repository by default in `/etc/apt/sources.list.d/pbs-enterprise.sources`, which fails to update without a key.

See [PBS package repositories](https://pbs.proxmox.com/docs/installation.html#package-repositories).

## Certificate Fingerprint

The SHA-256 fingerprint of the PBS server's self-signed TLS certificate. PVE needs this value when adding PBS as storage, because the certificate is not signed by a CA that PVE trusts. It is shown under **Dashboard → Show Fingerprint** in the PBS web UI.

See [PBS certificate management](https://pbs.proxmox.com/docs/sysadmin.html#certificate-management).

## OVMF

The UEFI firmware implementation used by QEMU/KVM guests. Proxmox exposes it as the **OVMF (UEFI)** BIOS option. The PBS VM boots with OVMF instead of the legacy SeaBIOS firmware.

See [OVMF (TianoCore)](https://github.com/tianocore/tianocore.github.io/wiki/OVMF).

## q35

A QEMU machine type that emulates a modern Intel Q35 chipset with PCIe, as opposed to the older `i440fx` type. Proxmox exposes it under **Machine** in the VM creation wizard. It is the usual pairing with OVMF.

See [QEMU machine types](https://www.qemu.org/docs/master/system/i386/pc.html).
