---
title: PBS-VM Overview
description: Overview of the PBS VM, the Proxmox Backup Server guest that stores scheduled backups of every other Proxmox guest on the OpenMediaVault NAS.
tags:
  - Homelab
  - Platform
  - PBS-VM
  - Proxmox-Backup-Server
---

## Overview

The PBS VM runs Proxmox Backup Server (PBS) as a guest on the Proxmox hypervisor. It receives scheduled backups of the other home lab guests and stores them on an NFS share exported by the OpenMediaVault NAS.

---

## PBS VM Role and Purpose

**Role:** Backup target for the Proxmox hypervisor. Proxmox VE pushes guest backups to PBS every six hours, and PBS deduplicates, prunes, verifies, and garbage-collects them on its own schedule.

**Placement:** PBS runs as VMID `107` on the same Dell Optiplex 5060 host that it protects. The backup data itself lives on the NAS (`10.10.0.13:/export/PBS`), so the chunk store survives a loss of the hypervisor's local disk.

**Address:** `10.10.0.7` on the home lab LAN, hostname `pbs.uhhhhh`. See [[Homelab/Logical/Home-network/Addressing-plan|Home Network Addressing Plan]].

---

## Guest OS

PBS ships as its own Debian-based appliance ISO (`proxmox-backup-server_4.2-1.iso`), so the guest OS and the service are documented together in one bucket rather than split into separate OS and service buckets.

- [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Proxmox-backup-server-glossary|Proxmox Backup Server Glossary]]

---

## Hosted Services

### Proxmox Backup Server

The backup server, its NFS-backed datastore, and its prune, garbage collection, and verification jobs. Setup is a sequential workflow:

- [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Setup/Pt 1, PBS-vm-creation-and-installation|PBS Setup Pt 1, VM Creation and Installation]]
- [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Setup/Pt 2, PBS-post-install-configuration|PBS Setup Pt 2, Post-Install Configuration]]
- [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Setup/Pt 3, PBS-nfs-datastore-and-maintenance-jobs|PBS Setup Pt 3, NFS Datastore and Maintenance Jobs]]

---

## Service Dependencies

**OpenMediaVault:** The datastore is the `PBS` NFS share on the NAS. See [[Homelab/Software/OpenMediaVault/Shares|OpenMediaVault Shares]]. If the NAS is unreachable, the datastore path `/mnt` is empty and backups fail.

**Proxmox VE:** PVE consumes PBS as a storage entry and runs the backup job. See [[Homelab/Software/Proxmox/Proxmox Backups to PBS on Proxmox Hypervisor|Proxmox Backups to PBS]].

---

## Performance Considerations

The VM is sized at 2 cores, 4096 MiB RAM, and a 32 GB system disk. The system disk holds only the OS; backup chunks go to the NFS share, so the system disk does not grow with the number of backups.

---

## Future Expansion

The PBS VM excludes itself from the backup job, so recovering PBS depends on reinstalling it from the setup sequence and re-adding the existing datastore on the NAS.
