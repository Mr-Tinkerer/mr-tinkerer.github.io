---
title: Tailscale Mesh and Subnet Routing on OpenWrt Router
description: Advertising the home lab's LAN subnet through the OpenWrt router over Tailscale, and resolving the custom .uhhhhh TLD with Tailscale split DNS.
tags:
  - Homelab
  - Tailscale
  - Networking
  - DNS
---

## Overview

This page covers advertising the home lab's LAN subnet through the router so every device is reachable over Tailscale, and resolving the home lab's custom TLD over Tailscale with split DNS.

## Advertising the LAN as a Subnet Route

Rather than installing Tailscale on every home lab device, the router advertises the entire LAN as a subnet route:

```
tailscale up --advertise-routes=10.10.0.0/28 --snat-subnet-routes=false
```

This only needs to run once — it persists across reboots. The advertised route then must be approved once from the Tailscale admin dashboard (`⋮` on the router's row → `Edit route settings…`).

After approval, other mesh devices can reach any LAN IP directly, including OpenMediaVault.

See [subnet route screenshot](Images/tailscale-omv-access-via-subnet-route-mobile-data.jpg) for reaching OMV's web UI from a phone on mobile data, via the router's advertised LAN subnet route.

See [[Homelab/Logical/Home-network/Addressing-plan|the addressing plan]] for the `10.10.0.0/28` subnet itself.

## Getting DNS to Follow over Tailscale

Routing alone does not make the home lab's `.uhhhhh` hostnames resolve for devices connected over Tailscale. Two pieces are required: OpenWrt must answer DNS queries arriving on the Tailscale interface, and Tailscale must send `.uhhhhh` queries to OpenWrt.

**OpenWrt listening interface:** dnsmasq only listens on the LAN interface by default. Add the Tailscale interface to its listening interfaces, as described in [[Homelab/Software/OpenWrt/OpenWrt DHCP and DNS Configuration on OpenWrt Router#Tailscale Interface|OpenWrt DHCP and DNS configuration]].

**Tailscale nameserver:** Tailscale is configured with OpenWrt (`10.10.0.14`) as a split DNS nameserver for the `uhhhhh` domain. See [[#Split DNS for the Custom TLD]].

---

## Split DNS for the Custom TLD

### Observed Issue: Global DNS Override

The original configuration set OpenWrt as a global nameserver with `Override DNS servers` enabled in the Tailscale admin console. Every DNS query from every Tailscale device was then sent to OpenWrt.

**Failure 1:** All name resolution on Tailscale devices fails whenever OpenWrt is down, including public domains unrelated to the home lab.

**Failure 2:** A device's local DNS servers are ignored while Tailscale is connected, so names served by the network the device is actually on stop resolving.

### Root Cause Analysis

**Mechanism:** With `Override DNS servers` enabled, Tailscale replaces each device's resolver configuration with the global nameserver list.

**The Problem:** OpenWrt becomes the only resolver for all domains, so it is a single point of failure for every query, and the device's own resolvers are discarded.

**The Requirement:** Only queries for the home lab's custom TLD (see [[Homelab/Logical/Home-network/Dns-naming-scheme|DNS naming scheme]]) need OpenWrt. Every other query must keep using the device's local DNS settings.

### Solution: Restrict OpenWrt to the `uhhhhh` Domain

Configure [[Tailscale-glossary#Split DNS|split DNS]] in the Tailscale admin console under **DNS → Nameservers**:

1. **Add Nameserver:** Select **Add nameserver → Custom** and enter `10.10.0.14`.
2. **Restrict to Domain:** Enable **Restrict to domain (Split DNS)** and set **Domain** to `uhhhhh`.
3. **Leave Exit Node Option Off:** Leave **Use with exit node** disabled, then save.
4. **Disable the Global Override:** Under **Global nameservers**, turn **Override DNS servers** off and remove OpenWrt from the global list, so the global entry reads **Local DNS settings**.

![[tailscale-split-dns-nameserver-for-uhhhhh.png]]
*Final Tailscale nameserver configuration: `10.10.0.14` serves only the `uhhhhh` split DNS domain, and global resolution falls back to each device's local DNS settings.*

### Verification

From a device connected to Tailscale, a `.uhhhhh` hostname (for example `omv.uhhhhh`) resolves to its LAN address, and a public domain still resolves. Stopping OpenWrt only breaks `.uhhhhh` names; public resolution continues through the device's local resolver.

### Red Herring: Mobile Browser DNS

Some mobile browsers use a built-in DNS resolver (secure DNS) that bypasses the OS-level resolver that Tailscale configures. If `.uhhhhh` names resolve in some apps but not in the browser, disable the browser's built-in secure DNS before investigating Tailscale or OpenWrt.
