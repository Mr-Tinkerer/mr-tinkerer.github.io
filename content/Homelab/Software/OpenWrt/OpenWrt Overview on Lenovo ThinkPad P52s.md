---
title: OpenWrt Overview on Lenovo ThinkPad P52s
description: What OpenWrt is used for in this home lab, and which services run on it.
tags:
  - Homelab
  - OpenWrt
---

## Overview

OpenWrt is the router OS running on the Lenovo ThinkPad P52s. Besides routing, it hosts the home lab's DNS, reverse proxy, and mesh-VPN services.

![[openwrt-router-services-diagram.png]]
*The services planned to run on the OpenWrt router: DNS, Nginx, and Tailscale.*

![[homelab-services-layout-diagram.png]]
*The broader plan for every service across the whole home lab at the time of hardware assembly, grouping services onto VMs so related services can be managed and networked together.*

## Pages in This Bucket

- [[Homelab/Software/OpenWrt/Installation|Installation]] — Sequential walkthrough of picking OpenWrt and getting it running on hardware
- [[Homelab/Software/OpenWrt/OpenWrt Wi-Fi Driver Installation on Lenovo ThinkPad P52s|Wi-Fi driver installation]]
- [[Homelab/Software/OpenWrt/OpenWrt Enterprise Wi-Fi (WPA2-EAP) Authentication on Lenovo ThinkPad P52s|Enterprise Wi-Fi authentication]]
- [[Homelab/Software/OpenWrt/OpenWrt GRUB Boot Timeout on Lenovo ThinkPad P52s|GRUB boot timeout]]
- [[Homelab/Software/OpenWrt/OpenWrt SSH Hardening on Lenovo ThinkPad P52s|SSH hardening]]
- [[Homelab/Software/OpenWrt/OpenWrt System Maintenance on Lenovo ThinkPad P52s|System maintenance]]
- [[Homelab/Software/OpenWrt/OpenWrt DHCP and DNS Configuration on OpenWrt Router|DHCP and DNS configuration]]
