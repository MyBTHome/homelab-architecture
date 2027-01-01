# TrueNAS Storage Pools, Datasets & Shares Sync

🤖 **Automation Type:** Self-Updating Infrastructure Documentation  
**Orchestrator:** <a href="{{ semaphore_public_url }}" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Sync Docs - TrueNAS`)  
**Target Destination:** **[TrueNAS](https://<service>.example.com/books/truenas)** Book → **Storage Pools, Datasets & Shares** Page

---

## 📋 Overview

This playbook queries the **TrueNAS SCALE REST API v2.0** (`truenas-vm`) directly from Semaphore (`localhost`) without requiring SSH access. It compiles system uptime/version, ZFS pool health and scrub dates, dataset capacities and ZFS user comments, Proxmox host hardware passthrough mappings (`pve-node-03` → VM `119`), and active SMB/NFS shares into a single living Markdown reference page.

---

## 📑 Synced Pages & Structure

| 📚 Book & Target Page | 📄 Template (`templates/`) | 📝 Contents |
| :--- | :--- | :--- |
| **TrueNAS** *(Book Root)*<br>↳ 📄 <a href="/books/truenas/page/storage-pools-datasets-shares" target="_blank" rel="noopener noreferrer"><strong>Storage Pools, Datasets & Shares</strong></a> | `truenas_storage.md.j2` | System version/uptime, ZFS pool health & last scrub timestamps, dataset capacities & comments, `pve-node-03` hardware passthrough mappings, and active SMB/NFS shares. |

---

## 📂 Repository Files (GitHub - <a href="{{ github_repo_url }}" target="_blank" rel="noopener noreferrer"><ansible-repo></a> private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `playbooks/sync_truenas_docs.yml` | Main playbook querying TrueNAS v2.0 system, pool, dataset, SMB, and NFS endpoints. |
| `templates/truenas_storage.md.j2` | Jinja2 template formatting dynamic GB/TB capacities, ZFS dataset comments, hardware backing notes, and SMB/NFS tables. |
| `tasks/publish_to_bookstack.yml` | Shared reusable BookStack API helper that locates the `TrueNAS` book and creates or updates the page. |

---

## 🔌 TrueNAS API Endpoints & Authentication

* **Authentication:** Bearer API Key (`Authorization: Bearer <truenas_api_key>`) stored in Semaphore Variable Group `TrueNAS API`
* **Endpoints Queried:**
  * `GET /api/v2.0/system/info` — Hostname, TrueNAS version, and uptime
  * `GET /api/v2.0/pool` — ZFS pool health, allocated/total capacity, and last scrub timestamp
  * `GET /api/v2.0/pool/dataset` — Dataset paths, used/free space, compression settings, and `user_properties.comments`
  * `GET /api/v2.0/sharing/smb` & `GET /api/v2.0/sharing/nfs` — Active SMB shares and NFS exports

---

## ⚙️ Semaphore Configuration

* **Task Template:** `Sync Docs - TrueNAS`
* **Variable Groups Attached:**
  * `BookStack API` (`bookstack_url`, `bookstack_token_id`, `bookstack_token_secret`, `semaphore_public_url`, `github_repo_url`)
  * `TrueNAS API` (`truenas_url`, `truenas_api_key`)
* **Schedule:** Runs sequentially via **`Sync Docs - All Services`** (`15 3 * * *` — Daily at 3:15 AM CST)