---
title: Generic Info
description: Information that applies across multiple contexts or projects in this vault.
tags:
  - Generic
---

# Generic Info

This domain contains information that applies across multiple projects or contexts in this vault, rather than being specific to a single hardware item, software service, or logical system.

## Libvirt

The libvirt and QEMU/KVM virtualization infrastructure used across multiple systems. This includes network modes, firmware and chipset options, virtual disk settings, VirtIO SCSI and SPICE display troubleshooting, external snapshots and their recovery, and converting VMware VMs to libvirt.

- [[Libvirt/Libvirt-glossary|Glossary]]
- [[Libvirt/Libvirt-Information|Libvirt information]]
- [[Libvirt/Libvirt-networking-and-firewall|Libvirt networking and firewall]]
- [[Libvirt/Virtual-disks-reference|Virtual disks reference]]
- [[Libvirt/Scsi-drive-troubleshooting|SCSI drive troubleshooting]]
- [[Libvirt/Spice-auto-resize-fix|SPICE auto-resize fix]]
- [[Libvirt/Libvirt-external-snapshots|External snapshots]]
- [[Libvirt/Libvirt-external-snapshot-recovery|External snapshot recovery]]
- VMware-migration (sequential workflow):
  - [[Libvirt/VMware-migration/Pt 1, Inventorying-the-VMware-source|Pt 1, Inventorying the VMware source]]
  - [[Libvirt/VMware-migration/Pt 2, Converting-vmdk-to-qcow2|Pt 2, Converting VMDK to QCOW2]]
  - [[Libvirt/VMware-migration/Pt 3, Importing-the-disk-into-libvirt|Pt 3, Importing the disk into libvirt]]
  - [[Libvirt/VMware-migration/Pt 4, Importing-vmware-snapshots-into-libvirt|Pt 4, Importing VMware snapshots into libvirt]]

## Linux-resize

Growing a Linux VM's root filesystem after enlarging its Proxmox virtual disk, one page per distro layout: LVM and XFS on Fedora, ext4 with a swapfile on Debian, and Btrfs with a relocated swap partition on openSUSE Leap. The procedures apply to any VM with the same layout, not only the home lab's.

- [[Generic-Info/Linux-resize/Linux-resize-glossary|Glossary]]
- [[Generic-Info/Linux-resize/Fedora VM Storage Expansion on Proxmox|Fedora VM storage expansion on Proxmox]]
- [[Generic-Info/Linux-resize/Debian VM Storage Expansion on Proxmox|Debian VM storage expansion on Proxmox]]
- [[Generic-Info/Linux-resize/openSUSE Leap VM Storage Expansion on Proxmox|openSUSE Leap VM storage expansion on Proxmox]]

## Llama.cpp

Llama.cpp installation, build concepts, and model terminology that apply across multiple Llama.cpp instances. Note that machine-specific benchmarks and hardware tuning remain in their respective buckets.

- [[Generic-Info/Llama-cpp/Llama-cpp-glossary|Glossary]]
