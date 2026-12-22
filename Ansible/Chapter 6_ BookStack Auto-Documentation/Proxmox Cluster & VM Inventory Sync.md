# Proxmox Cluster & VM Inventory Sync

🤖 **Automation Type:** Self-Updating Infrastructure Documentation  
**Orchestrator:** <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Sync Docs - Proxmox Inventory`)  
**Target Destination:** **Proxmox** Book → **pve-node-01**, **pve-node-02**, & **pve-node-03** Chapters (3 Pages)

---

## 📋 Overview

This playbook automatically queries the **`proxmox-cluster`** cluster (`pve-node-01`, `pve-node-02`, `pve-node-03`) and updates the **Proxmox** book in BookStack. It creates a chapter for each physical node and maintains a live **`VM & LXC Inventory`** page containing host temperatures, uptime, CPU/RAM allocation ratios, and guest IPv4 addresses.

---

## 📑 Synced Chapters & Pages

| 📚 Chapter & Target Page | 📄 Template (`templates/`) | 📝 Contents |
| :--- | :--- | :--- |
| **pve-node-01**<br>↳ 📄 <a href="/books/proxmox/page/vm-lxc-inventory" target="_blank" rel="noopener noreferrer"><strong>VM & LXC Inventory</strong></a> | `proxmox_node_inventory.md.j2` | Host telemetry (IPv4, uptime, CPU package temp), CPU/RAM allocation ratios, and `pve-node-01` QEMU/LXC guest grid. |
| **pve-node-02**<br>↳ 📄 <a href="/books/proxmox/page/vm-lxc-inventory-80z" target="_blank" rel="noopener noreferrer"><strong>VM & LXC Inventory</strong></a> | `proxmox_node_inventory.md.j2` | Host telemetry (IPv4, uptime, CPU package temp), CPU/RAM allocation ratios, and `pve-node-02` QEMU/LXC guest grid. |
| **pve-node-03**<br>↳ 📄 <a href="/books/proxmox/page/vm-lxc-inventory-iDD" target="_blank" rel="noopener noreferrer"><strong>VM & LXC Inventory</strong></a> | `proxmox_node_inventory.md.j2` | Host telemetry (IPv4, uptime, CPU package temp), CPU/RAM allocation ratios, and `pve-node-03` QEMU/LXC guest grid. |

---

## 🏗️ Architecture & Data Flow

1. **Node Telemetry (SSH):** Connects directly to `pve-node-01`, `pve-node-02`, and `pve-node-03` to gather host IPv4 addresses, uptime, and CPU package temperatures from `/sys/class/thermal` and `/sys/class/hwmon`.
2. **Cluster & Guest Specs (Proxmox API):** Queries `/api2/json/nodes`, `community.proxmox.proxmox_vm_info`, LXC network interfaces, and QEMU Guest Agent network interfaces using a read-only `PVEAuditor` API token.
3. **Markdown Rendering (Jinja2):** Formats host capacity ratios (`assigned / physical total`) and guest tables via `templates/proxmox_node_inventory.md.j2`.
4. **Idempotent Sync (BookStack REST API):** Checks if each node chapter (`pve-node-01`, `pve-node-02`, `pve-node-03`) and `VM & LXC Inventory` page exists—creating them if missing or updating them in place (`PUT`) without duplicating pages.

---

## 📂 Repository Files (GitHub - <a href="https://github.com/Homelab/homelab-ansible/tree/main" target="_blank" rel="noopener noreferrer">homelab-ansible</a> private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `collections/requirements.yml` | Ensures `community.proxmox` is installed by Semaphore before execution. |
| `playbooks/sync_proxmox_docs.yml` | Main playbook: gathers host temps, queries Proxmox API, extracts LAN IPs, and loops through nodes. |
| `playbooks/sync_single_node.yml` | Helper task file: creates/updates the per-node Chapter and `VM & LXC Inventory` page via BookStack API. |
| `templates/proxmox_node_inventory.md.j2` | Jinja2 template rendering the node summary card, capacity allocation table, and guest grid. |

---

## ⚙️ Prerequisites & Semaphore Configuration

### 1. Semaphore Runner Dependencies (`semaphore` LXC `100`)
Installed via `apt` on the bare-metal Ubuntu LXC hosting Semaphore:
```bash
apt update && apt install -y python3-proxmoxer python3-requests
```

### 2. Semaphore Variable Groups (`BookStack API` & `ProxmoxVE API`)

| 📦 Variable Group | 🔑 Variable | 📝 Description |
| :--- | :--- | :--- |
| **`BookStack API`** | `bookstack_url` | Base URL of the BookStack instance |
| **`BookStack API`** | `bookstack_token_id` | BookStack API Token ID (`Ansible Semaphore`) |
| **`BookStack API`** | `bookstack_token_secret` | BookStack API Token Secret |
| **`ProxmoxVE API`** | `proxmox_api_host` | Proxmox cluster endpoint (`pve.example.com` / `pve-node-01.example.com`) |
| **`ProxmoxVE API`** | `proxmox_api_user` | Proxmox user (`labuser@Authentik`) |
| **`ProxmoxVE API`** | `proxmox_token_id` | Proxmox API Token ID (`bookstack`, assigned `PVEAuditor` role on `/`) |
| **`ProxmoxVE API`** | `proxmox_token_secret` | Proxmox API Token Secret |


### 3. Semaphore Task Template
* **Task Template:** `Sync Docs - Proxmox Inventory`
* **Playbook:** `playbooks/sync_proxmox_docs.yml`
* **Inventory:** `Homelab Proxmox Nodes`
* **Variable Groups Attached:** `BookStack API`, `ProxmoxVE API`
* **Schedule:** Runs sequentially via **`Sync Docs - All Services`** (`15 3 * * *` — Daily at 3:15 AM CST)