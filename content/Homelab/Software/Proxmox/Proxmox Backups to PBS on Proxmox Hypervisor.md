---
title: Proxmox Backups to PBS on Proxmox Hypervisor
description: Adding the PBS VM as a Proxmox VE storage entry and scheduling a six-hourly snapshot backup job for every guest except the template and PBS itself.
tags:
  - Homelab
  - Proxmox
  - Proxmox-Backup-Server
  - Backup
---

## Overview

Connect Proxmox VE to the [[Homelab/Platform/PBS-VM/Index|PBS VM]] and schedule automatic backups of the home lab guests to its `pbs` datastore.

---

## Prerequisites

- **PBS Datastore:** The `pbs` datastore created in [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Setup/Pt 3, PBS-nfs-datastore-and-maintenance-jobs|PBS Setup Pt 3, NFS Datastore and Maintenance Jobs]].
- **PBS Credentials:** The PBS `root@pam` password set in [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Setup/Pt 2, PBS-post-install-configuration|PBS Setup Pt 2]].

---

## Add PBS as Storage

1. **Open the Dialog:** In the PVE web UI, go to **Datacenter → Storage → Add → Proxmox Backup Server**.
2. **Fill in the General Tab:**

| Field | Value |
|---|---|
| ID | `PBS` |
| Server | `10.10.0.7` |
| Username | `root@pam` |
| Password | PBS root password |
| Datastore | `pbs` |
| Namespace | Root |
| Nodes | All (No restrictions) |
| Enable | Checked |

3. **Copy the Fingerprint:** In the PBS web UI, go to **Dashboard → Show Fingerprint** and copy the value.
4. **Paste the Fingerprint:** Paste it into the **Fingerprint** field in the PVE dialog and click **Add**.

**Username:** `root@pam` grants PVE full administrative rights on PBS. This is a deliberate interim choice; a dedicated PBS user or API token limited to the `DatastoreBackup` role on the `pbs` datastore is planned.

**Fingerprint:** PBS uses a self-signed certificate, so PVE pins the server by its [[Homelab/Platform/PBS-VM/Proxmox-Backup-Server/Proxmox-backup-server-glossary#Certificate Fingerprint|Certificate Fingerprint]] instead of validating it against a CA. Without the fingerprint, PVE refuses the TLS connection.

---

## Schedule the Backup Job

1. **Open the Dialog:** Go to **Datacenter → Backup → Add**.
2. **General Tab:**

| Field | Value |
|---|---|
| Node | All |
| Storage | `PBS` |
| Schedule | `0/6:00` |
| Selection mode | Exclude selected VMs |
| Excluded guests | `100` (`BLANK`), `107` (`PBS`) |
| Mode | Snapshot |
| Enable | Checked |

3. **Note Template Tab:** Set **Backup Notes** to:
    ```text
    AUTO BACKUP MADE for {{guestname}} @ {{node}} To Dell PBS
    ```
4. **Create:** Click **Create**.

**Schedule:** `0/6:00` is a systemd calendar event that starts at `00:00` and repeats every six hours: `00:00`, `06:00`, `12:00`, `18:00`. None of these overlap the PBS maintenance window (`02:00` to `04:00`).

**Selection Mode:** `Exclude selected VMs` backs up every guest not on the exclusion list, so new guests are included automatically.

**Excluded Guests:**

- **`100` (`BLANK`):** A stopped placeholder VM with nothing to protect.
- **`107` (`PBS`):** The backup server itself. Backing it up into its own datastore is circular; a failed PBS VM could not restore itself from a datastore it serves.

**Mode:** [[Proxmox-glossary#Snapshot Backup Mode|Snapshot]] backs up running guests without stopping them.

**Note Template:** The template variables `{{guestname}}` and `{{node}}` expand per backup, which makes automated backups distinguishable from manual ones in the PBS content list.

---

## Verification

Select the new job under **Datacenter → Backup** and click **Run now**. The task log for each guest ends with `INFO: Finished Backup of VM <vmid>`, and the backups appear under **Datastore → pbs → Content** in the PBS web UI.

---

## Related Documentation

- [[Homelab/Platform/PBS-VM/Index|PBS-VM Overview]]: The backup server's role, dependencies, and recovery notes.
- [[Homelab/Logical/Virtual-machines/Vm-allocation|VM Allocation on Proxmox Hypervisor]]: The guest roster the backup job covers.
