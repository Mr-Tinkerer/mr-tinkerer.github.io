---
title: PBS Setup Pt 3, NFS Datastore and Maintenance Jobs
description: Mounting the OpenMediaVault PBS share over NFS, creating the pbs datastore, and scheduling its prune, garbage collection, and verification jobs.
tags:
  - Homelab
  - PBS-VM
  - Proxmox-Backup-Server
  - NFS
  - OpenMediaVault
---

## Prerequisites

- [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Setup/Pt 1, PBS-vm-creation-and-installation|PBS Setup Pt 1, VM Creation and Installation]]: PBS installed at `10.10.0.7`.
- [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Setup/Pt 2, PBS-post-install-configuration|PBS Setup Pt 2, Post-Install Configuration]]: PBS updated and the QEMU guest agent installed.
- **NAS Share:** The `PBS` shared folder exported over NFS from OpenMediaVault at `10.10.0.13:/export/PBS`. See [[Homelab/Software/OpenMediaVault/Shares|OpenMediaVault Shares]].

---

## Overview

Store PBS backups on the NAS instead of the VM's 32 GB system disk, then schedule the jobs that keep that datastore within its retention policy and verified.

---

## Mount the NFS Share

Open **Administration → Shell** and add the share to `/etc/fstab`:

```bash
nano /etc/fstab
```

Append the following line:

```text
10.10.0.13:/export/PBS /mnt nfs defaults 0 0
```

Reload systemd so it generates a mount unit from the new `fstab` entry, then mount it:

```bash
systemctl daemon-reload
mount -a
```

**Mount Point:** The share mounts directly on `/mnt`, which becomes the datastore's backing path in the next section.

---

## Create the Datastore

Go to **Datastore → Add Datastore** and fill in the **General** tab:

| Field | Value |
|---|---|
| Name | `pbs` |
| Datastore type | Local |
| Backing path | `/mnt` |
| GC schedule | `daily` |
| Prune schedule | `daily` |

Under **Prune Options**, set **Keep Last** to `7` and **Keep Daily** to `1`, then click **Add**.

**Datastore Type:** `Local` is correct for an NFS mount because PBS sees `/mnt` as an ordinary directory; the network share is handled entirely by the OS mount.

---

## Schedule the Maintenance Jobs

The creation dialog only accepts preset schedules such as `daily`. Set explicit times afterwards so the jobs run in a fixed order: [[Proxmox-backup-server-glossary#Prune Job|prune]] first, then [[Proxmox-backup-server-glossary#Verification Job|verify]], then [[Proxmox-backup-server-glossary#Garbage Collection (GC)|garbage collection]] to reclaim the chunks that pruning released.

Go to **Datastore → pbs → Prune & GC Jobs**:

1. **Garbage Collection:** Under **Garbage Collect Jobs**, click **Edit** and set **GC Schedule** to `04:00`.
2. **Prune Job:** Under **Prune Jobs**, select the default job on namespace `Root` and click **Edit**. Set **Prune Schedule** to `02:00`, **Keep Last** to `7`, and **Keep Daily** to `1`. Leave **Enabled** checked.

Go to **Datastore → pbs → Verify Jobs** and click **Add**:

3. **Verification Job:** Set **Schedule** to `03:00`, enable **Skip Verified**, and set **Re-Verify After** to `30` days. Leave **Namespace** at `Root` and **Max. Depth** at `Full`.

| Job | Time | Setting |
|---|---|---|
| Prune | `02:00` | Keep Last `7`, Keep Daily `1` |
| Verify | `03:00` | Skip Verified, Re-Verify After `30` days |
| Garbage collection | `04:00` | Default |

---

## Verification

**Mount:** `findmnt /mnt` in the PBS shell reports `10.10.0.13:/export/PBS` with filesystem type `nfs` or `nfs4`.

**Datastore:** **Datastore → pbs → Summary** shows the NAS share's capacity, not the 32 GB system disk.

**Jobs:** **Prune & GC Jobs** and **Verify Jobs** list the three schedules above.

> [!warning] **Caveat: Datastore Depends on the NAS**
> `/mnt` is an ordinary directory when the NFS mount is missing. If the NAS is down when PBS boots, the datastore points at the empty local directory on the 32 GB system disk. Confirm `findmnt /mnt` before investigating failed backup or verification tasks.

---

## Next Step

The datastore is ready. The remaining configuration happens on the Proxmox VE side: adding PBS as storage and scheduling the backup job.

- [[Homelab/Software/Proxmox/Proxmox Backups to PBS on Proxmox Hypervisor|Proxmox Backups to PBS on Proxmox Hypervisor]]
