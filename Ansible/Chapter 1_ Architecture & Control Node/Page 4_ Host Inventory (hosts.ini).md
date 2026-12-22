# Page 4: Host Inventory (hosts.ini)

## Overview
Rather than storing plain-text inventory files on disk or committing private hostnames to GitHub, Homelab manages all host inventories directly inside **Semaphore UI** (`Static` INI format). Inventories are separated by **SSH authentication method** and grouped into **day-based patching waves**.

* **DNS Resolution:** All active hosts use internal FQDNs (`*.example.com`) resolved via OPNsense Unbound DNS and KeaDCHP, except the local control node (`semaphore`), which executes locally (`ansible_connection=local`).
* **Port:** Standard SSH port `22` is used across all targets (Proxmox/PBS web UI ports `:8006` and `:8007` are not used by Ansible).

---

## 1. Inventory: `Homelab Fleet`
* **User Credentials:** `labuser SSH Key` (Authentik LDAP / SSSD)
* **Target Playbook:** `playbooks/apt-update.yml` (`safe` upgrade + conditional reboot)

```ini
# Monday Wave (Mondays @ 11:00 PM America/Chicago)
[monday_wave]
apptainer ansible_host=apptainer.example.com
unifi-controller ansible_host=unifi-controller.example.com

# Wednesday Wave (Wednesdays @ 11:00 PM America/Chicago)
[wednesday_wave]
buntuvm ansible_host=buntuvm.example.com

# Control Node (Local execution without SSH)
[control_node]
semaphore ansible_connection=local
```

---

## 2. Inventory: `Homelab Proxmox Nodes`
* **User Credentials:** `labuser SSH Key` (Authentik LDAP / SSSD)
* **Target Playbook:** `playbooks/proxmox-update.yml` (`dist-upgrade` + conditional reboot on staggered days)

```ini
# Proxmox VE Cluster Hypervisors (Fri / Sat / Sun @ 11:00 PM)
[proxmox_nodes]
pve-node-01 ansible_host=pve-node-01.example.com
pve-node-02 ansible_host=pve-node-02.example.com
pve-node-03 ansible_host=pve-node-03.example.com

# Proxmox Backup Servers (Wed @ 11:15 PM / Thu @ 11:00 PM)
[pbs_servers]
pbs-primary ansible_host=pbs-primary.example.com
pbs-secondary ansible_host=pbs-secondary.example.com
```

---

## 3. Inventory: `Homelab mail-server`
* **User Credentials:** `mail-server Root SSH Key` (Static key stored in Vaultwarden; isolated VLAN)
* **Target Playbook:** `playbooks/apt-update.yml` (Mondays @ 11:15 PM)

```ini
[monday_wave]
mail-server ansible_host=mail-server.example.com
```

---

## 4. Excluded Infrastructure
The following cluster guests are intentionally excluded from automated `apt` inventories:

| VM / CT | Hostname | Reason for Exclusion |
| :--- | :--- | :--- |
| **1001** | `OPNsense` | FreeBSD OS (uses `pkg` and OPNsense firmware updater, not `apt`) |
| **105** | `WinVM` | Windows OS |
| **119** | `truenas` | TrueNAS appliance (uses built-in TrueNAS train updater; never run raw `apt upgrade`) |
| **198 / 199** | `dns-primary` / `dns-secondary` | Powered off / decommissioned DNS containers |