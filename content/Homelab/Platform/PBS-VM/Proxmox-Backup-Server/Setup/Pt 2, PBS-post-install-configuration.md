---
title: PBS Setup Pt 2, Post-Install Configuration
description: Changing the PBS root password, replacing the enterprise repository with the no-subscription repository, updating PBS, and installing the QEMU guest agent.
tags:
  - Homelab
  - PBS-VM
  - Proxmox-Backup-Server
---

## Prerequisites

- [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Setup/Pt 1, PBS-vm-creation-and-installation|PBS Setup Pt 1, VM Creation and Installation]]: PBS installed at `10.10.0.7` and the web UI reachable on port `8007`.

---

## Overview

Bring a fresh PBS install to a maintainable state: a new root password, a package repository that updates without a subscription key, a fully upgraded system, and a running QEMU guest agent.

---

## Change the Root Password

1. **Open User Management:** Go to **Configuration → Access Control → User Management**.
2. **Select root:** Select the `root` user in realm `pam`.
3. **Set the Password:** Click **Change Password**, enter the new password twice, and click **OK**.

---

## Switch Package Repositories

**Mechanism:** PBS ships with the [[Homelab/Software/Proxmox/Proxmox-glossary#Enterprise Repository|Enterprise Repository]] enabled in `/etc/apt/sources.list.d/pbs-enterprise.sources` (`https://enterprise.proxmox.com/debian/pbs`, suite `trixie`, component `pbs-enterprise`).

**The Problem:** Without a subscription key, `apt` cannot authenticate against the enterprise repository and every update check fails.

**The Requirement:** Disable the enterprise repository and add the [[Proxmox-backup-server-glossary#No-Subscription Repository|No-Subscription Repository]] instead.

1. **Open Repositories:** Go to **Administration → Repositories**.
2. **Disable Enterprise:** Select the `pbs-enterprise` entry and click **Disable**.
3. **Add No-Subscription:** Click **Add**, select `No-Subscription` from the **Repository** dropdown, and click **Add**.

---

## Update the System

1. **Refresh:** Go to **Administration → Updates** and click **Refresh**.
2. **Upgrade:** Click **Upgrade** and let the upgrade finish in the console window.
3. **Reboot:** Reboot the VM so a new kernel, if any, takes effect.

---

## Install the QEMU Guest Agent

The VM option **QEMU Agent** set in Pt 1 only creates the virtio channel. The guest needs the agent daemon to answer on it, which lets PVE read the VM's IP address and issue clean shutdowns and filesystem freezes.

Open **Administration → Shell** and run:

```bash
apt install qemu-guest-agent
apt autoremove
```

---

## Verification

**Repositories:** **Administration → Repositories** shows `pbs-no-subscription` enabled and `pbs-enterprise` disabled, and **Administration → Updates** refreshes without errors.

**Guest Agent:** In the PVE web UI, the PBS VM's **Summary** page lists its IP addresses, which only appear when the agent is responding.

---

## Next Step

PBS is updated and reporting to PVE. The next step mounts the NAS share and creates the datastore and its maintenance jobs.

- [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Setup/Pt 3, PBS-nfs-datastore-and-maintenance-jobs|PBS Setup Pt 3, NFS Datastore and Maintenance Jobs]]
