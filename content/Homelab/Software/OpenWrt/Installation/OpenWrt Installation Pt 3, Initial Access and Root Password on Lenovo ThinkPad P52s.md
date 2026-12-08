---
title: OpenWrt Installation Pt 3, Initial Access and Root Password on Lenovo ThinkPad P52s
description: Discovering the router laptop had no Ethernet port, transplanting the install, and the quirks of first login.
tags:
  - Homelab
  - OpenWrt
  - Installation
---

## Prerequisites

- [[Homelab/Software/OpenWrt/Installation/OpenWrt Installation Pt 1, Choosing the Router OS on Lenovo ThinkPad P52s|Pt 1, Choosing the router OS]]
- [[Homelab/Software/OpenWrt/Installation/OpenWrt Installation Pt 2, Flashing and Booting on Lenovo ThinkPad P52s|Pt 2, Flashing and booting]] — OpenWrt installed to the laptop's internal drive and booting successfully.

---

## No Ethernet Port

The Acer Aspire 3 laptop that OpenWrt was installed onto turned out to have no Ethernet port at all — only Wi-Fi. Since a router needs a wired LAN side, the NVMe drive (already containing the working OpenWrt install) was moved into the Lenovo ThinkPad P52s instead. See the ThinkPad's [[Homelab/Hardware/Lenovo-Thinkpad-P52s/Lenovo-thinkpad-p52s-gotchas|Secure Boot gotcha]] for the boot failure hit during that move.

## First Login to LuCI

With both the router and a management machine connected to the same switch, `https://192.168.1.1` (OpenWrt's default LAN address) opened the LuCI web UI login page.

### Password Quirk

Since the root account had no password set yet (this was a fresh install after the transplant/reinstall), any password entered at the login screen was accepted — LuCI lets into the root account with any input until a root password is explicitly set. After logging in this way, a real password was set immediately from `System → Administration`.

---

This completes the base install. See [[Homelab/Software/OpenWrt/OpenWrt Wi-Fi Driver Installation on Lenovo ThinkPad P52s|Wi-Fi driver installation]] next.
