# OPNsense Full Infrastructure & Security Sync

🤖 **Automation Type:** Self-Updating Infrastructure Documentation  
**Orchestrator:** <a href="{{ semaphore_public_url }}" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Sync Docs - OPNsense`)  
**Target Destination:** **OPNsense** Book → **Chapter 1: Auto-Synced Reference** (3 Pages) & **Chapter 3: Crowdsec** (1 Page)

---

## 📋 Overview

This playbook queries the **OPNsense REST API** directly from Semaphore (`localhost`) without requiring SSH access to the firewall. It compiles live interface states, Kea DHCPv4 static reservations and active leases, firewall rules and aliases, Unbound DNS host overrides, WireGuard instances/peers, Dynamic DNS status, and CrowdSec active decisions/alerts into four auto-sorted Markdown reference pages in BookStack.

---

## 📑 Synced Pages & Structure

| 📚 Chapter & Target Page | 📄 Template (`templates/`) | 📝 Contents |
| :--- | :--- | :--- |
| **Chapter 1: Auto-Synced Reference**<br>↳ 📄 <a href="/books/opnsense/page/page-1-network-dhcp-inventory" target="_blank" rel="noopener noreferrer"><strong>Page 1: Network & DHCP Inventory</strong></a> | `opnsense_network.md.j2` | Installed firmware version, active interfaces/VLANs, Kea static reservations (with UUID-to-CIDR resolution), and numerically sorted active DHCP leases. |
| **Chapter 1: Auto-Synced Reference**<br>↳ 📄 <a href="/books/opnsense/page/page-2-firewall-rules-ipport-aliases-and-unbound-dns-overrides" target="_blank" rel="noopener noreferrer"><strong>Page 2: Firewall rules, IP/port aliases, and Unbound DNS overrides</strong></a> | `opnsense_firewall_dns.md.j2` | Automation firewall rules, stacked firewall aliases, and IP-sorted Unbound DNS host overrides with active flags. |
| **Chapter 1: Auto-Synced Reference**<br>↳ 📄 <a href="/books/opnsense/page/page-3-wireguard-instancespeers-dynamic-dns" target="_blank" rel="noopener noreferrer"><strong>Page 3: WireGuard instances/peers & Dynamic DNS</strong></a> | `opnsense_vpn_security.md.j2` | WireGuard server instances, numerically sorted client tunnel IPs, and Dynamic DNS (`os-ddclient`) WAN status. |
| **Chapter 3: Crowdsec**<br>↳ 📄 <a href="/books/opnsense/page/page-1-crowdsec-active-decisions" target="_blank" rel="noopener noreferrer"><strong>Page 1: CrowdSec Active Decisions</strong></a> | `opnsense_crowdsec.md.j2` | CrowdSec LAPI status, active IP bans/decisions, and recent alerts with GeoIP/ASN origin details. |

---

## 📂 Repository Files (GitHub - <a href="{{ github_repo_url }}" target="_blank" rel="noopener noreferrer">homelab-ansible</a> private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `playbooks/sync_opnsense_docs.yml` | Main playbook querying all OPNsense REST endpoints (`GET` and `POST {}`) and publishing all 4 pages. |
| `templates/opnsense_network.md.j2` | Jinja2 template for interfaces, Kea DHCP reservations, and epoch-formatted active leases. |
| `templates/opnsense_firewall_dns.md.j2` | Jinja2 template for firewall rules, stacked alias values, and Unbound DNS host overrides. |
| `templates/opnsense_vpn_security.md.j2` | Jinja2 template for WireGuard instances/peers and Dynamic DNS status. |
| `templates/opnsense_crowdsec.md.j2` | Jinja2 template for CrowdSec active decisions and recent alerts. |
| `tasks/publish_to_bookstack.yml` | Shared reusable BookStack API helper that locates books/chapters and creates or updates pages. |

---

## 🔌 OPNsense API Endpoints & Authentication

* **Service Account:** `ansible` (member of `admins` group; API key/secret stored in Semaphore Variable Group `OPNsense API`)
* **Endpoints Queried:**
  * `GET /api/core/firmware/info` — Installed OPNsense version
  * `GET /api/interfaces/overview/interfacesInfo` — Physical & VLAN interfaces
  * `GET /api/kea/leases4/search`, `searchReservation`, `searchSubnet` — Kea DHCPv4 leases, reservations, and subnet CIDRs
  * `POST /api/firewall/filter/searchRule` & `/api/firewall/alias/searchItem` — Firewall rules and aliases
  * `POST /api/unbound/settings/searchHostOverride` & `searchDomainOverride` — Unbound split-DNS overrides
  * `POST /api/wireguard/server/searchServer` & `client/searchClient` — WireGuard instances and peers
  * `POST /api/dyndns/accounts/searchItem` — Dynamic DNS (`os-ddclient`) status
  * `GET /api/crowdsec/service/status`, `POST /api/crowdsec/decisions/search`, `POST /api/crowdsec/alerts/search` — CrowdSec LAPI status, bans, and alerts

---

## ⚙️ Semaphore Configuration

* **Task Template:** `Sync Docs - OPNsense`
* **Variable Groups Attached:**
  * `BookStack API` (`bookstack_url`, `bookstack_token_id`, `bookstack_token_secret`, `semaphore_public_url`, `github_repo_url`)
  * `OPNsense API` (`opnsense_url`, `opnsense_api_key`, `opnsense_api_secret`)
* **Schedule:** Runs sequentially via **`Sync Docs - All Services`** (`15 3 * * *` — Daily at 3:15 AM CST)