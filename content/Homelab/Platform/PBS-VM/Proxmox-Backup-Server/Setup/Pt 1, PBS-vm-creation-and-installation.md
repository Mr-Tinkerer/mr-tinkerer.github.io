---
title: PBS Setup Pt 1, VM Creation and Installation
description: Creating the Proxmox Backup Server VM on the Proxmox hypervisor and running the PBS 4.2 installer with a static address on the home lab LAN.
tags:
  - Homelab
  - PBS-VM
  - Proxmox-Backup-Server
  - Proxmox
---

## Prerequisites

None — this is the first step.

- **ISO:** `proxmox-backup-server_4.2-1.iso` uploaded to Proxmox storage. See [[Homelab/Software/Proxmox/Proxmox Virtual Machines on Proxmox Hypervisor|Proxmox Virtual Machines]] for attaching install media.

---

## Overview

Create the VM that hosts [[Proxmox-backup-server-glossary#Proxmox Backup Server (PBS)|Proxmox Backup Server]] and install PBS onto it with a static address on `10.10.0.0/28`.

---

## VM Settings

Create the VM through the Proxmox VM creation wizard with the following values:

| Setting | Value |
|---|---|
| Name | `PBS` |
| VMID | `107` |
| Start at boot | Enabled |
| ISO | `proxmox-backup-server_4.2-1.iso` |
| Machine | [[Proxmox-backup-server-glossary#q35|q35]] |
| BIOS | [[Proxmox-backup-server-glossary#OVMF|OVMF (UEFI)]] |
| QEMU Agent | Enabled |
| Disk bus | SCSI |
| Disk size | 32 GB |
| Discard | Enabled |
| SSD emulation | Enabled |
| Cores | 2 |
| Memory | 4096 MiB |

**Start at boot:** PVE runs the backup job on a schedule, so PBS must already be running whenever the hypervisor is up.

**Discard and SSD emulation:** Discard passes guest TRIM requests through to the hypervisor's storage, so space freed inside the guest is released on the host.

**QEMU Agent:** Enables the [[Generic-Info/Libvirt/Libvirt-glossary#QEMU Guest Agent|QEMU Guest Agent]] channel on the VM. The agent package itself is installed in [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Setup/Pt 2, PBS-post-install-configuration|Pt 2]].

---

## Installer Settings

Boot the VM from the ISO and step through the graphical installer:

1. **Target Disk:** Select `/dev/sda (QEMU HARDDISK) (32.00 GiB)`.
2. **Location:** Country `Canada`, timezone `America/Toronto`, keyboard layout `U.S. English`.
3. **Root Credentials:** Set the root password (minimum 8 characters) and an administrator email address.
4. **Network:** Configure the management interface:

| Field | Value |
|---|---|
| Management interface | `nic0` (`virtio_net`) |
| Hostname (FQDN) | `pbs.uhhhhh` |
| IP address (CIDR) | `10.10.0.7/28` |
| Gateway | `10.10.0.14` |
| DNS server | `10.10.0.14` |

**Pin network interface names:** Left enabled, so the interface keeps the name `nic0` if the virtual NIC layout changes.

**Hostname:** `pbs.uhhhhh` follows the home lab's custom TLD. See [[Homelab/Logical/Home-network/Dns-naming-scheme|DNS Naming Scheme]].

5. **Install:** Confirm the summary and install. The VM reboots into PBS.

---

## Verification

Browse to `https://10.10.0.7:8007` and log in as `root` with realm `Linux PAM`. A certificate warning is expected because PBS uses a self-signed certificate.

---

## Next Step

PBS is installed and reachable. The next step sets a new root password, switches to the free package repository, updates the system, and installs the QEMU guest agent.

- [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Setup/Pt 2, PBS-post-install-configuration|PBS Setup Pt 2, Post-Install Configuration]]
