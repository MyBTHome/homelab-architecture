# UniFi Network Infrastructure & Wireless Sync

🤖 **Automation Type:** Self-Updating Infrastructure Documentation  
**Orchestrator:** <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Sync Docs - Unifi`)  
**Target Destination:** **[Unifi](https://<service>.example.com/books/unifi)** Book → **4 Chapters** (`Hardware & Switching`, `Switching & VLANs`, `Wireless (Wi-Fi)`, `Client Management`)

---

## 📋 Overview

Queries the local UniFi OS Server running on **Proxmox VM `1007` (`unifi-controller` on node `pve-node-01`)** via its Podman gateway REST API (port `11443`) to document managed Layer 2 switches and access points, physical uplink topology, switch port allocations/PoE usage, site/STP/global AP settings, Layer 2 VLANs, switch port profiles, wireless SSIDs (including PPSK VLAN assignments), AP radio configurations, RF environment/channel saturation, active wired/wireless clients, and known/blocked client aliases.

---

## 📑 Synced Chapters & Pages

| 📚 Chapter & Target Page | 📄 Template (`templates/`) | 📝 Contents |
| :--- | :--- | :--- |
| **Hardware & Switching**<br>↳ 📄 <a href="/books/unifi/page/devices-physical-topology" target="_blank" rel="noopener noreferrer"><strong>Devices & Physical Topology</strong></a> | `unifi_devices.md.j2` | Managed switches/APs inventory, firmware versions, OPNsense-rooted ASCII uplink topology, and per-switch port speed/PoE tables. |
| **Hardware & Switching**<br>↳ 📄 <a href="/books/unifi/page/site-stp-global-ap-settings" target="_blank" rel="noopener noreferrer"><strong>Site, STP & Global AP Settings</strong></a> | `unifi_settings.md.j2` | Spanning Tree Protocol (RSTP), Jumbo Frames, Wireless Meshing toggle, Nightly Channel Optimization, SSH, Syslog, and console identity. |
| **Switching & VLANs**<br>↳ 📄 <a href="/books/unifi/page/networks-vlans-port-profiles" target="_blank" rel="noopener noreferrer"><strong>Networks, VLANs & Port Profiles</strong></a> | `unifi_vlans_ports.md.j2` | Layer 2 VLAN IDs, IGMP snooping states, and switch port profile native/tagged network mappings. |
| **Wireless (Wi-Fi)**<br>↳ 📄 <a href="/books/unifi/page/ssids-radio-configuration" target="_blank" rel="noopener noreferrer"><strong>SSIDs & Radio Configuration</strong></a> | `unifi_wlans.md.j2` | Configured SSIDs, PPSK multi-VLAN mappings, security modes, bands, client isolation, PMF, and live AP radio channel/Tx power settings. |
| **Wireless (Wi-Fi)**<br>↳ 📄 <a href="/books/unifi/page/rf-environment-channel-saturation" target="_blank" rel="noopener noreferrer"><strong>RF Environment & Channel Saturation</strong></a> | `unifi_rf_environment.md.j2` | Live per-AP airtime utilization (own vs. external interference) and filtered neighboring networks stronger than `-75 dBm`. |
| **Client Management**<br>↳ 📄 <a href="/books/unifi/page/active-fixed-ip-clients" target="_blank" rel="noopener noreferrer"><strong>Active & Fixed-IP Clients</strong></a> | `unifi_clients.md.j2` | Active wired clients (mapped to switch and port) and wireless clients (mapped to AP, SSID, and radio/channel), sorted numerically by IP. |
| **Client Management**<br>↳ 📄 <a href="/books/unifi/page/known-offline-client-aliases" target="_blank" rel="noopener noreferrer"><strong>Known & Offline Client Aliases</strong></a> | `unifi_known_clients.md.j2` | Directory of named/aliased clients (online and offline), device notes, manufacturer OUI, and blocked MAC addresses. |

---

## 📂 Repository Files (GitHub - <a href="https://github.com" target="_blank" rel="noopener noreferrer"><ansible-repo></a> private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `playbooks/sync_unifi_docs.yml` | Authenticates to UniFi OS Server, queries `/proxy/network/api/s/default/*` endpoints, and pushes rendered Markdown to BookStack. |
| `templates/unifi_devices.md.j2` | Renders hardware inventory, ASCII physical topology tree, and per-switch port allocation tables. |
| `templates/unifi_settings.md.j2` | Renders site-wide switching, STP, global AP, and management/syslog settings. |
| `templates/unifi_vlans_ports.md.j2` | Renders Layer 2 VLANs and switch port profiles with resolved network names. |
| `templates/unifi_wlans.md.j2` | Renders wireless SSIDs, PPSK VLAN assignments, and per-AP radio telemetry. |
| `templates/unifi_rf_environment.md.j2` | Renders AP channel utilization and nearby high-signal neighbor APs. |
| `templates/unifi_clients.md.j2` | Renders IP-sorted active wired and wireless client distribution tables. |
| `templates/unifi_known_clients.md.j2` | Renders aliased/noted client inventory and blocked clients table. |
| `tasks/publish_to_bookstack.yml` | Shared reusable BookStack API helper that locates the target book/chapter and creates or updates each page. |

---

## 🔌 Data Sources & Authentication

* **Authentication:** Local-only View-Only admin session cookie (`POST /api/auth/login`) using credentials stored in Semaphore Variable Group `Unifi API`
* **Endpoints Queried (`https://192.168.0...`):**
  * `GET /stat/device` — Managed UniFi switches, APs, uplinks, port tables, and radio telemetry
  * `GET /rest/setting` — Site-wide switching, STP, global AP, management, and syslog configurations
  * `GET /rest/networkconf` — Layer 2 networks and VLAN configurations
  * `GET /rest/portconf` — Switch port profiles and native/tagged VLAN rules
  * `GET /rest/wlanconf` — Wireless SSIDs, PPSK password-to-VLAN mappings, and security/band settings
  * `GET /stat/rogueap` — Neighboring AP scan results for RF channel saturation analysis
  * `GET /stat/sta` — Active wired and wireless client associations
  * `GET /rest/user` — Known/offline client aliases, device notes, and blocked client flags

---

## ⚙️ Semaphore Configuration

* **Task Template:** `Sync Docs - Unifi`
* **Variable Groups Attached:**
  * `BookStack API` (`bookstack_url`, `bookstack_token_id`, `bookstack_token_secret`, `semaphore_public_url`, `github_repo_url`)
  * `Unifi API` (`unifi_url`, `unifi_username`, `unifi_password`)
* **Schedule:** Runs sequentially via `Sync Docs - All Services` (`15 3 * * *` — Daily at 3:15 AM CST)