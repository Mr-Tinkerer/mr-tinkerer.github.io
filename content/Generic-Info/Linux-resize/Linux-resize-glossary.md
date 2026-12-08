---
title: Linux Resize Glossary
description: Terms used across the Linux-resize bucket for growing partitions, LVM volumes, and ext4, XFS, and Btrfs filesystems in Linux VMs after enlarging their Proxmox virtual disks.
tags:
  - Generic
  - Linux-resize
  - glossary
---

## Overview

Terms used across the Linux-resize pages: [[Generic-Info/Linux-resize/Fedora VM Storage Expansion on Proxmox|Fedora]] (LVM and XFS), [[Generic-Info/Linux-resize/Debian VM Storage Expansion on Proxmox|Debian]] (ext4 and a swapfile), and [[Generic-Info/Linux-resize/openSUSE Leap VM Storage Expansion on Proxmox|openSUSE Leap]] (Btrfs and a relocated swap partition). Btrfs itself is defined canonically in the [[Homelab/Software/OpenMediaVault/OpenMediaVault-Glossary#BTRFS|OpenMediaVault Glossary]].

---

## Partition Tables and Partitions

### GPT

The GUID Partition Table, the partition table format used by UEFI systems. It stores a primary header at the start of the disk and a backup header at the end. After a virtual disk grows, the backup header is no longer at the end of the disk, which is why `parted` offers to **Fix** the table before editing. Default Debian and openSUSE Leap VM installs use GPT with an EFI partition, a root partition, and a swap partition after root; that swap partition blocks growing root in place.

See [GUID Partition Table (Wikipedia)](https://en.wikipedia.org/wiki/GUID_Partition_Table).

### growpart

A utility from the `cloud-utils-growpart` package that extends a partition into free space immediately after it, without changing its start sector. It is the partition-growing step on the Fedora and openSUSE pages. A `NOCHANGE: partition cannot be grown` result means there is no free space directly after the partition, either because the guest has not seen the new disk size or because another partition (usually swap) is in the way.

See [growpart(1) (man page)](https://manpages.ubuntu.com/manpages/jammy/man1/growpart.1.html).

### fdisk

An interactive partition table editor from `util-linux`. Its commands are single letters (`p` print, `d` delete, `n` new, `w` write), and nothing is written to disk until `w`. Deleting and recreating a partition entry changes only the table, not the data, which is what makes the Debian in-place root expansion possible when the original start sector is reused.

See [fdisk (Arch Wiki)](https://wiki.archlinux.org/title/Fdisk).

### parted

A partition editor from GNU that runs both interactively and as single commands. `parted rm` deletes a partition, `mkpart` creates one, and `resizepart` moves a partition's **end position**, not its size. The openSUSE page uses it to remove and recreate the swap partition and to shrink root before recreating swap.

See [parted (Arch Wiki)](https://wiki.archlinux.org/title/Parted).

---

## LVM

### LVM (Logical Volume Manager)

A Linux storage layer that pools partitions into resizable logical volumes. A default Fedora install places root and swap on LVM, so growing root takes three steps after the partition grows: the physical volume, then the logical volume, then the filesystem.

See [LVM (Arch Wiki)](https://wiki.archlinux.org/title/LVM).

### Physical Volume (PV)

A partition or whole disk initialized for LVM, such as `/dev/sda3`. It is the building block of a volume group, and `sudo pvs` shows its size and free space.

### Volume Group (VG)

A pool of one or more physical volumes, such as `fedora`. Logical volumes are allocated from its free space, shown in the `VFree` column of `sudo vgs`.

### Logical Volume (LV)

A partition-like volume allocated from a volume group, such as `/dev/fedora/root`. It can grow while mounted, and `sudo lvs` shows its size.

### pvresize

Updates an LVM physical volume to the current size of its partition. It is needed after `growpart`, because LVM does not detect the larger partition on its own; until it runs, the volume group has no new free space.

See [pvresize(8) (man page)](https://man7.org/linux/man-pages/man8/pvresize.8.html).

### lvextend

Grows a logical volume from free space in its volume group. `-l +100%FREE` allocates all remaining free extents, and `-r` also resizes the filesystem on it in the same command.

See [lvextend(8) (man page)](https://man7.org/linux/man-pages/man8/lvextend.8.html).

---

## Filesystems

### ext4

The default Linux filesystem on Debian. It can be grown while mounted, but only into space its partition already covers, so the partition must be enlarged first. It can also be shrunk offline, unlike XFS.

See [ext4 (Arch Wiki)](https://wiki.archlinux.org/title/Ext4).

### resize2fs

The ext2/ext3/ext4 resize tool from `e2fsprogs`. Without a size argument, it grows the filesystem to fill its partition, and it works online for growth on a mounted filesystem. It does not apply to XFS (`xfs_growfs`) or Btrfs (`btrfs filesystem resize`).

See [resize2fs(8) (man page)](https://man7.org/linux/man-pages/man8/resize2fs.8.html).

### XFS

A journaling filesystem and the default root filesystem on Fedora Server. It can be grown online with `xfs_growfs` but cannot be shrunk, which rules out the shrink-root-then-recreate-swap approach on the openSUSE page for XFS roots.

See [XFS (Arch Wiki)](https://wiki.archlinux.org/title/XFS).

### xfs_growfs

Grows a mounted XFS filesystem to fill its underlying device. It takes the mount point (`/`), not the device path, and `resize2fs` cannot be used in its place.

See [xfs_growfs(8) (man page)](https://man7.org/linux/man-pages/man8/xfs_growfs.8.html).

### btrfs filesystem resize

The Btrfs resize command. `btrfs filesystem resize max /` grows the filesystem to fill its partition, and a size argument shrinks it. One resize covers every subvolume (`/home`, `/var`, `/.snapshots`), because they all share one filesystem.

See [btrfs-filesystem(8) (Btrfs docs)](https://btrfs.readthedocs.io/en/latest/btrfs-filesystem.html).

### findmnt

Shows which device and filesystem type are mounted at a path. `findmnt /` identifies the root filesystem's device and type before choosing a resize tool.

See [findmnt(8) (man page)](https://man7.org/linux/man-pages/man8/findmnt.8.html).

### df

Reports used and available space on mounted filesystems. `df -h /` is the final check on every page, because it shows the filesystem size rather than the partition or volume size.

See [df(1) (man page)](https://man7.org/linux/man-pages/man1/df.1.html).

---

## Swap

### Swapfile

A regular file used as swap space instead of a dedicated partition. It can be created, resized, or removed without touching the partition table, which avoids the swap-after-root layout that blocks partition growth. It is created with `fallocate`, restricted with `chmod 600`, formatted with `mkswap`, and listed in `/etc/fstab` as `/swapfile none swap sw 0 0`.

See [Swap: Swap file (Arch Wiki)](https://wiki.archlinux.org/title/Swap#Swap_file).

### Swap UUID

The filesystem UUID that `mkswap` writes to a swap partition, shown by `blkid`. Recreating a swap partition generates a new UUID unless `mkswap -U <old-uuid>` reuses the old one. Every reference to the old UUID (`/etc/fstab`, `resume=`) must then be updated.

See [Persistent block device naming (Arch Wiki)](https://wiki.archlinux.org/title/Persistent_block_device_naming).

### resume= Kernel Parameter

The kernel command-line parameter that names the swap device holding a hibernation image. openSUSE sets it to the swap partition's UUID in `/etc/default/grub` and the initrd. If that UUID no longer exists, boot waits indefinitely with `A start job is running for /dev/disk/by-uuid/<old-uuid>`.

See [Hibernation (Arch Wiki)](https://wiki.archlinux.org/title/Power_management/Suspend_and_hibernate#Hibernation).

### dracut

The initramfs generator used by openSUSE and Fedora. The initramfs embeds the `resume=` device, so after changing it, `dracut -f --regenerate-all` rebuilds every initramfs with the new UUID.

See [dracut (Arch Wiki)](https://wiki.archlinux.org/title/Dracut).
