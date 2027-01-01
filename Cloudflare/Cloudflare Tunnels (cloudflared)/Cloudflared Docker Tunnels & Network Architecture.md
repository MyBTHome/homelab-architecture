# Cloudflared Docker Tunnels & Network Architecture

## Overview
External access to homelab applications, SSH endpoints, and private CIDRs is handled by two outbound-only **`cloudflared`** tunnel containers (**docker-host** and **TrueNAS**). Each `cloudflare-tunnel` (`Nginx-Cloudflared`) service runs alongside **Nginx Proxy Manager (NPM)** inside its host's reverse proxy Docker Compose stack (managed via **Arcane**) and attaches to the host's shared external proxy-net network (`proxy` on `docker-host`, `npm` on `truenas-vm`).

* **Related Docs:**
  * See **[Split DNS & Traffic Routing Architecture](https://<service>.example.com/books/reverse-proxy/page/split-dns-traffic-routing-architecture)** (in the **Reverse Proxy** book) for how external Cloudflare Tunnel routes pair with local OPNsense Unbound DNS overrides and NPM.
  * See the **[Page 5: Standard Operating Procedure — Creating a New Compose Project](https://<service>.example.com/books/docker/page/page-5-standard-operating-procedure-creating-a-new-compose-project)** book for full Docker Compose stack definitions, environment variables, and secret mappings.

---

## Active Tunnel & Proxy-net network Mapping

| Host Node | Host IP | Shared Docker Network | Tunnel Name | Container Name | Primary Role |
|---|---|---|---|---|---|
| **docker-host** | `10.0.0.x` | `proxy` | **docker-host** | `Nginx-Cloudflared` | General homelab apps, Authentik, Nextcloud, and SSH gateways |
| **truenas-vm** | `10.0.0.x` | `npm` | **TrueNAS** | `Nginx-Cloudflared` | Storage, media services, and private subnet CIDR routing |
| **homelab-vm** | `10.0.0.x` | `npm` | *(None — local NPM only)* | — | Webmail & autodiscover routing |

---

## Shared External Docker Networks (`proxy` & `npm`)

### Why Route Over Shared Docker Networks?
* **Reduced Internal Attack Surface:** Because `Nginx-Cloudflared` and NPM reach backend containers directly over the internal Docker bridge network, application containers **do not need `ports:` exposed on the host OS**—preventing direct `<host-ip>:<port>` access from other devices on the LAN/VLAN.
* **No Hardcoded Host IPs:** Containers attached to the host's shared bridge network (`proxy` on docker-host; `npm` on TrueNAS and mail-server) resolve each other via Docker's internal DNS using container names and internal ports (e.g., `http://cloud:80`, `http://server:9000`, `http://ollama-webui:8080`).
* **Unified Routing:** Both **NPM** and **`Nginx-Cloudflared`** sit on the same shared network, allowing local NPM routes and public Cloudflare Tunnel routes to target the exact same container endpoints cleanly.
* **Resilient to Restarts:** Container IP changes during Arcane updates or reboots never break tunnel or proxy routing.

### Attaching New App Containers
When adding a new service in **Arcane**, attach it to the host's external proxy-net network (`proxy` on `docker-host`, or `npm` on `truenas-vm` and `homelab-vm`) and omit host `ports:` mappings unless local LAN port access is explicitly required.

---

## Route Types & Addressing Patterns

### 1. Published Web Applications (Container-to-Container)
To publish a new web application, add a **Public Hostname** route in the <a href="https://cloudflare.com" target="_blank" rel="noopener noreferrer">Cloudflare Zero Trust Tunnels</a> dashboard (and follow the Split DNS checklist in **Split DNS & Traffic Routing Architecture** to add a matching local override in <a href="https://example.com" target="_blank" rel="noopener noreferrer">OPNsense Unbound DNS Overrides</a>). When the target app sits on `proxy` or `npm`, point the route directly to its internal container name and internal port:
* **Authentik:** `<service>.example.com` → `http://server:9000`
* **Nextcloud:** `<service>.example.com` → `http://cloud:80`
* **Ollama WebUI:** `<service>.example.com` → `http://ollama-webui:8080`
* **Rocket.Chat:** `<service>.example.com` → `http://rocket:3000`

### 2. Browser-Rendered / Tunneled SSH Endpoints
To expose an internal SSH host, add an `ssh://` route in <a href="https://cloudflare.com" target="_blank" rel="noopener noreferrer">Cloudflare Zero Trust Tunnels</a> and protect it with an Authentik OIDC policy in <a href="https://cloudflare.com" target="_blank" rel="noopener noreferrer">Cloudflare Zero Trust Access</a>:
* `<service>.example.com` → `ssh://10.0.0.x`
* `<service>.example.com` → `ssh://10.0.0.x`
* `<service>.example.com` → `ssh://10.0.0.x`
* `<service>.example.com` → `ssh://10.0.0.x`

### 3. Private Network CIDR Routes
Manage private subnet CIDR routes in the <a href="https://cloudflare.com" target="_blank" rel="noopener noreferrer">Cloudflare Zero Trust Tunnels</a> dashboard so **Cloudflare WARP** clients can reach internal LAN/VLAN resources remotely without traditional port-forwarded VPNs.

---

## Troubleshooting & Maintenance
* **502 Bad Gateway on a Tunneled App:**
  1. Verify the target container and `Nginx-Cloudflared` are running and healthy in **Arcane**.
  2. Confirm both `Nginx-Cloudflared` and the target container are attached to the host's shared network (`docker network inspect proxy` on docker-host, or `docker network inspect npm` on TrueNAS).
  3. Confirm the route in <a href="https://cloudflare.com" target="_blank" rel="noopener noreferrer">Cloudflare Zero Trust Tunnels</a> uses the **internal container port** (e.g., `:80` or `:8080`), not a host-mapped port.
* **Updating `cloudflared`:** Handled automatically via **Arcane's** scheduled container update and pruning jobs (`--no-autoupdate` keeps image versions controlled by Arcane).