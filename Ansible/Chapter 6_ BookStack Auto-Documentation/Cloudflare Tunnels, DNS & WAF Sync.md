# Cloudflare Tunnels, DNS & WAF Sync

🤖 **Automation Type:** Self-Updating Infrastructure Documentation  
**Orchestrator:** <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Sync Docs - Cloudflare`)  
**Target Destination:** **[Cloudflare](https://<service>.example.com/books/cloudflare)** Book → **Cloudflare Tunnels (cloudflared) / DNS & Domain Management** → **3 Live Inventory Pages**

---

## 📋 Overview

Queries the **Cloudflare REST & GraphQL APIs** to automatically document active **Cloudflare Zero Trust Tunnels**, published hostname ingress rules, WARP private network CIDR routes, Zero Trust Access applications, `example.com` zone DNS records, custom WAF firewall rules, and 24-hour zone HTTP request/threat metrics—upserting three dedicated documentation pages inside the **Cloudflare** book.

---

## 📑 Synced Chapters & Pages

| 📚 Chapter & Target Page | 📄 Template (`templates/`) | 📝 Contents |
| :--- | :--- | :--- |
| **Cloudflare Tunnels (cloudflared)**<br>↳ 📄 <a href="/books/cloudflare/page/tunnel-routes-zero-trust-inventory" target="_blank" rel="noopener noreferrer"><strong>Tunnel Routes & Zero Trust Inventory</strong></a> | `cloudflare_tunnels.md.j2` | Live tunnel status (`🟢 Healthy`), `cloudflared` client versions, active edge connector counts, published hostname ingress routes per tunnel, WARP private CIDR routes, and Zero Trust Access applications. |
| **DNS & Domain Management**<br>↳ 📄 <a href="/books/cloudflare/page/dns-records-inventory" target="_blank" rel="noopener noreferrer"><strong>DNS Records Inventory</strong></a> | `cloudflare_dns.md.j2` | Zone status and plan summary alongside a complete sorted table of `example.com` DNS records (`A`, `CNAME`, `MX`, `TXT`), targets, TTLs, and proxy status (`🟠 Proxied` vs. `⚪ DNS Only`). |
| **DNS & Domain Management**<br>↳ 📄 <a href="/books/cloudflare/page/waf-custom-firewall-rules" target="_blank" rel="noopener noreferrer"><strong>WAF Custom Firewall Rules</strong></a> | `cloudflare_waf.md.j2` | Active custom WAF firewall rules, actions, filter expressions, 24-hour HTTP request and threat totals (`httpRequests1dGroups`), and direct links to the Cloudflare WAF Rules and Security Events portals. |

---

## 📂 Repository Files (GitHub - <a href="https://github.com" target="_blank" rel="noopener noreferrer"><ansible-repo></a> private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `playbooks/sync_cloudflare_docs.yml` | Main playbook querying Cloudflare's Tunnel, Access, Zone DNS, WAF, and GraphQL endpoints and coordinating BookStack page updates. |
| `tasks/sync_single_cf_page.yml` | Reusable BookStack API helper locating each target chapter and creating or updating its corresponding documentation page. |
| `templates/cloudflare_tunnels.md.j2` | Jinja2 template formatting active tunnels, ingress rules, CIDR routes, and Access apps. |
| `templates/cloudflare_dns.md.j2` | Jinja2 template formatting `example.com` zone overview metrics and DNS records. |
| `templates/cloudflare_waf.md.j2` | Jinja2 template formatting custom WAF rules, 24-hour traffic/threat counters, and direct Cloudflare dashboard links. |
| `playbooks/sync_all_docs.yml` | Master documentation playbook importing `sync_cloudflare_docs.yml` for automated daily runs. |

---

## 🔌 Data Sources & Authentication

* **Authentication:** Read-only Account API Token (`Authorization: Bearer`) and Account ID stored in Semaphore Variable Group `Cloudflare API` (scoped to `Entire Account` Read + `All Domains` DNS/WAF/Analytics Read)
* **Endpoints Queried:**
  * `GET /client/v4/accounts/{account_id}/cfd_tunnel?is_deleted=false` — Retrieves active tunnels, connection health, and `cloudflared` client versions
  * `GET /client/v4/accounts/{account_id}/cfd_tunnel/{tunnel_id}/configurations` — Retrieves published hostname ingress rules and origin request settings
  * `GET /client/v4/accounts/{account_id}/teamnet/routes?is_deleted=false` — Retrieves WARP private subnet CIDR routes
  * `GET /client/v4/accounts/{account_id}/access/apps` — Retrieves Zero Trust Access applications to cross-reference protected hostnames
  * `GET /client/v4/zones?name=example.com` & `GET /client/v4/zones/{zone_id}/dns_records?per_page=500` — Retrieves `example.com` zone metadata and all DNS records
  * `GET /client/v4/zones/{zone_id}/rulesets/phases/http_request_firewall_custom/entrypoint` — Retrieves custom WAF firewall rules and filter expressions
  * `POST /client/v4/graphql` (`httpRequests1dGroups`) — Retrieves 24-hour zone HTTP request and threat totals

---

## ⚙️ Semaphore Configuration

* **Task Templates:** `Sync Docs - Cloudflare` *(standalone)* & `Sync Docs - All Services` *(master)*
* **Variable Groups Attached:**
  * `BookStack API` (`bookstack_url`, `bookstack_token_id`, `bookstack_token_secret`, `semaphore_public_url`)
  * `Cloudflare API` (`cf_account_id`, `cf_api_token`)
* **Recommended Schedule:** `15 3 * * *` (Daily at 3:15 AM CST via `Sync All Docs`)