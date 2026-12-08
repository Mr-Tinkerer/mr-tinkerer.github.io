---
title: Debian Overview on Productivity VM
description: The Debian guest OS shared by every service on the Productivity VM.
tags:
  - Homelab
  - Debian
---

## Networking

The Debian installer didn't give an IP configuration step, so it came up using DHCP by default. A static IP was set instead by editing `/etc/network/interfaces`:

```
# The primary network interface
allow-hotplug ens18
iface ens18 inet static
    address 10.10.0.2/28
    gateway 10.10.0.14
    dns-nameservers 10.10.0.14
```

---

## Storage

The guest's root filesystem is ext4 on a GPT disk. The original swap partition after root was replaced with a 1 GB `/swapfile` when the disk was expanded. See [[Generic-Info/Linux-resize/Debian VM Storage Expansion on Proxmox|Debian VM Storage Expansion on Proxmox]].
