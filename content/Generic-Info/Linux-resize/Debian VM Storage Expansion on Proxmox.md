---
title: Debian VM Storage Expansion on Proxmox
description: Growing the ext4 root partition of a Debian VM with fdisk after enlarging its Proxmox virtual disk, by removing the swap partition behind root and replacing it with a swapfile.
tags:
  - Homelab
  - Debian
  - Virtualization
  - Linux-resize
  - Proxmox
  - Disk
  - ext4
---

## Overview

Expand the ext4 root filesystem of a Debian VM after its virtual disk has been enlarged in Proxmox, on a [[Generic-Info/Linux-resize/Linux-resize-glossary#GPT|GPT]] layout where a swap partition sits directly after root. The swap partition is removed, root is recreated at the same start sector with `fdisk`, and swap moves to a [[Generic-Info/Linux-resize/Linux-resize-glossary#Swapfile|swapfile]].

---

## Prerequisites

- **Disk Grown in Proxmox:** The VM's virtual disk already enlarged under **Hardware → Disk Action → Resize**. See [[Generic-Info/Linux-resize/openSUSE Leap VM Storage Expansion on Proxmox|openSUSE Leap VM Storage Expansion on Proxmox]] for the Proxmox-side GUI and `qm resize` commands.
- **Backup:** A current Proxmox backup or snapshot of the VM. See [[Homelab/Software/Proxmox/Proxmox Backups to PBS on Proxmox Hypervisor|Proxmox Backups to PBS]].
- **Layout:** GPT partition table, ext4 root, dedicated swap partition after root. This is the layout the Debian installer's guided partitioning produces, and the layout of the home lab's [[Homelab/Platform/Productivity-VM/Debian/Debian-overview|Productivity VM]].

---

## Observed Issue

**Symptom:** After the Proxmox resize, `lsblk` shows the larger disk, but `df -h /` still reports the old root filesystem size.

**Isolation:** The new space is unallocated at the end of the disk. The swap partition (`/dev/sda3`) sits between the root partition (`/dev/sda2`) and that space.

---

## Root Cause Analysis

**Mechanism:** A partition can only grow into free space immediately after its last sector.

**The Problem:** The swap partition occupies the sectors directly after root, so root cannot be extended in place.

**The Requirement:** Remove the swap partition, recreate the root partition entry with its original start sector and a new end sector at the end of the disk, then grow the filesystem. Recreating a partition entry with the same start sector leaves the filesystem data untouched, because `fdisk` edits only the partition table.

---

## Solution and Implementation Steps

### 1. Identify the Disk Layout

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo fdisk -l
df -hT
```

Identify the EFI partition (usually `/dev/sda1`), root (usually `/dev/sda2`), and swap (usually `/dev/sda3`). The steps below assume these numbers; adjust them if the layout differs.

### 2. Disable the Swap Partition

```bash
sudo swapoff /dev/sda3
```

Open `/etc/fstab` and comment out the swap entry:

```text
# UUID=xxxx-xxxx none swap sw 0 0
```

### 3. Record the Root Start Sector

```bash
sudo fdisk /dev/sda
```

At the `fdisk` prompt, enter `p` and record the **Start** value of the root partition:

```text
/dev/sda2  1556480  40822783  39266304  18.7G Linux filesystem
```

In this example the start sector is `1556480`. This value must not change.

### 4. Delete Swap and Recreate Root

Still inside `fdisk`:

1. **Delete Swap:** `d`, then `3`.
2. **Delete the Root Entry:** `d`, then `2`.
3. **Recreate Root:** `n`, then `2`.
4. **First Sector:** Enter the recorded start sector exactly (`1556480` in the example).
5. **Last Sector:** Press Enter to accept the default, the end of the disk.
6. **Keep the Signature:** If `fdisk` asks whether to remove the existing `ext4` signature, answer `N`.
7. **Review:** Enter `p` and confirm that the EFI partition is unchanged, root starts at its original sector and ends at the end of the disk, and the swap partition is gone.
8. **Write:** Enter `w` only after the review passes.

### 5. Reboot

```bash
sudo reboot
```

After the reboot, `lsblk` shows `/dev/sda2` at the new size. Reboot again if the kernel still reports the old partition size.

### 6. Grow the Filesystem

```bash
sudo resize2fs /dev/sda2
```

[[Generic-Info/Linux-resize/Linux-resize-glossary#resize2fs|resize2fs]] grows a mounted ext4 filesystem online to fill its partition.

### 7. Create a Swapfile

Create a 1 GB swapfile to replace the removed partition:

```bash
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

**Permissions:** `chmod 600` restricts the file to root; `swapon` warns about insecure permissions otherwise, because swap may contain memory from any process.

### 8. Persist the Swapfile

Add the following line to `/etc/fstab`:

```text
/swapfile none swap sw 0 0
```

---

## Verification

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -h /
swapon --show
```

The final state has the EFI partition unchanged, the ext4 root partition spanning the rest of the disk, no swap partition, and `/swapfile` listed by `swapon --show` and present in `/etc/fstab`.

> [!warning] **Caveat: Start Sector and Signature**
> Recreating root at any start sector other than the original one, or answering `Y` to the `ext4` signature prompt, destroys access to the existing filesystem. Do not format the partition at any point in this procedure.

---

## Related Documentation

- [[Generic-Info/Linux-resize/openSUSE Leap VM Storage Expansion on Proxmox|openSUSE Leap VM Storage Expansion on Proxmox]]: The same swap-after-root problem on Btrfs, solved with `parted` and a recreated swap partition, including the stale `resume=` UUID trap.
- [[Generic-Info/Linux-resize/Fedora VM Storage Expansion on Proxmox|Fedora VM Storage Expansion on Proxmox]]: The LVM and XFS equivalent.
- [[Generic-Info/Linux-resize/Linux-resize-glossary|Linux Resize Glossary]]: Terms used on this page.
