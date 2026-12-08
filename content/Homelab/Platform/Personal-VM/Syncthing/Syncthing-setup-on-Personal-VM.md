---
title: Syncthing Setup on Personal VM (openSUSE)
description: Running Syncthing as a Podman Quadlet on the Personal VM, with its data on an OpenMediaVault NFS share, as a redundant copy of folders synced from other devices.
tags:
  - Homelab
  - Personal-VM
  - Syncthing
  - Podman
  - NFS
---

## Overview

[[Syncthing-glossary#Syncthing|Syncthing]] runs on the Personal VM (`10.10.0.3`) as an always-on peer that receives a redundant copy of folders from other devices. Its data lives on an [[Homelab/Software/OpenMediaVault/OpenMediaVault-Glossary#NFS|NFS]] share on the NAS rather than on the VM's own disk.

---

## Prerequisites

- **OpenMediaVault:** Admin access to the NAS web UI at `10.10.0.13`. See [[Homelab/Software/OpenMediaVault/Shares|OpenMediaVault Shares]].
- **Personal VM:** SSH access as the `pers` user, with Podman installed. See [[Homelab/Platform/Personal-VM/Opensuse/Opensuse-gotchas|openSUSE Gotchas]] for SELinux and `firewalld` defaults on this VM.
- **Quadlet:** [Syncthing.container](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Homelab/Personal%20VM/Syncthing.container). See [[Generic-Info/Podman/Podman-Quadlet|Podman Quadlet Deployment]].

---

## Create the Syncthing Share on OpenMediaVault

1. **Log In:** Open the OpenMediaVault web UI.
2. **Create the Shared Folder:** Create a new shared folder named `syncthing` with permissions `Administrator: read/write, Users: read/write, Others: no access`.
3. **Export over NFS:** Create an NFS share for the `syncthing` folder with client `0.0.0.0/1` and privilege `Read/Write`.
4. **Apply:** Apply the pending configuration changes.

**Client Scope:** `0.0.0.0/1` matches every address from `0.0.0.0` to `127.255.255.255`. This is intentionally wider than the `10.10.0.0/28` scope used by the other exports on [[Homelab/Software/OpenMediaVault/Shares|OpenMediaVault Shares]].

---

## Mount the Share on the Personal VM

1. **Create the Mount Point:**
    ```bash
    mkdir ~/syncthing
    ```
2. **Install the NFS Client:**
    ```bash
    sudo zypper install nfs-client
    ```
3. **Add the fstab Entry:** Open `/etc/fstab` as root and append:
    ```text
    10.10.0.13:/export/syncthing /home/pers/syncthing nfs defaults 0 0
    ```
4. **Reload and Mount:** systemd generates mount units from `/etc/fstab`, so reload it before mounting:
    ```bash
    sudo systemctl daemon-reload
    sudo mount -a
    ```

---

## Install Syncthing

1. **Pull the Image:**
    ```bash
    podman pull docker.io/syncthing/syncthing:latest
    ```
2. **Install the Quadlet:** Place [Syncthing.container](https://github.com/Mr-Tinkerer/Project-Dump/blob/main/Homelab/Personal%20VM/Syncthing.container) in `~/.config/containers/systemd/`.
3. **Reload the User Daemon:** Quadlet generates `syncthing.service` from the `.container` file on reload:
    ```bash
    systemctl --user daemon-reload
    ```
4. **Start the Service:**
    ```bash
    systemctl --user start syncthing
    ```

**Quadlet Settings:**

- **`Network=host`:** The container shares the VM's network namespace, so the GUI listens directly on `10.10.0.3:8384` and the sync protocol ports need no mapping.
- **`UserNS=keep-id`:** Maps the `pers` user's UID (`1000`) into the container unchanged, so files Syncthing writes on the NFS share are owned by `pers` instead of a subordinate UID.
- **`Volume=%h/syncthing/:/var/syncthing/:Z`:** Mounts the NFS-backed `~/syncthing` as Syncthing's home directory. The `:Z` suffix relabels it for SELinux; see [[Homelab/Platform/Personal-VM/Opensuse/Opensuse-glossary#`:Z` Volume Relabel Suffix|`:Z` Volume Relabel Suffix]].
- **`WantedBy=default.target`:** Starts the service with the user session.

---

## Configure Syncthing

1. **Open the GUI:** Browse to `http://10.10.0.3:8384`.
2. **Decline Telemetry:** Reject **Allow Anonymous Usage Reporting**.
3. **Secure the GUI:** Go to **Actions → Settings → GUI** and set:
    - **GUI Authentication User:** `Owner`
    - **GUI Authentication Password:** a password of choice
    - **Use HTTPS for GUI:** Enabled
4. **Apply:** Save the settings and wait for Syncthing to restart.
5. **Log In Again:** Reload the GUI over HTTPS (`https://10.10.0.3:8384`) and log in with the new credentials.

**GUI Authentication:** A fresh Syncthing instance has no GUI password. Anyone who can reach port `8384` can add devices and read shared folders until authentication is set.

---

## Pair Devices and Share Folders

1. **Copy the Device ID:** Click the value next to **Identification** to display the Personal VM's [[Syncthing-glossary#Device ID|Device ID]] and its QR code.
2. **Add the Personal VM on Each Device:** On each other device, add a remote device and paste the ID or scan the QR code.
3. **Accept the Invite:** Wait for the device invitation to appear in the Personal VM's GUI and accept it.
4. **Share Folders:** From the other device, share each folder that needs a redundant copy with the Personal VM.
5. **Set the Folder Path:** When accepting a shared folder on the Personal VM, set its path to `~/<folder label>`, for example `~/Obsidian`. Inside the container `~` is `/var/syncthing`, so the folder lands at `~/syncthing/Obsidian` on the VM and on the NAS share.
6. **Enable Versioning for Obsidian:** For the `Obsidian` folder, set **File Versioning** to [[Syncthing-glossary#Simple File Versioning|Simple File Versioning]].

**Versioning:** Syncthing propagates deletions and overwrites to every peer. Simple File Versioning on the Personal VM keeps the replaced copy in `.stversions/` inside the folder, so an accidental deletion on another device is recoverable from the NAS-backed copy.

---

## Verification

**Mount:** `findmnt ~/syncthing` reports `10.10.0.13:/export/syncthing`.

**Service:** `systemctl --user status syncthing` reports `active (running)`.

**Sync:** Each shared folder in the Personal VM GUI shows **Up to Date**, and its files appear on the NAS under the `syncthing` shared folder.

---

## Related Documentation

- [[Homelab/Platform/Personal-VM/Index|Personal-VM Overview]]: The VM hosting this service.
- [[Homelab/Logical/Containerization/Tool-choices|Tool-choice philosophy]]: Why services run on Podman Quadlet instead of Docker.
