# Split DNS & Traffic Routing Architecture

## Overview
All `<name>.example.com` services use **Split DNS** so devices on the local LAN/VPN route directly to their respective local reverse proxy at full gigabit speed, while external devices route securely through <a href="https://dash.cloudflare.com/<APP_ID>/tunnels" target="_blank" rel="noopener noreferrer">Cloudflare Zero Trust Tunnels</a> (`cloudflared`) with zero open WAN firewall ports.

To ensure Split DNS works seamlessly for **both local-only and Cloudflare-tunneled services**, every `<name>.example.com` application must have:
1. A matching **Proxy Host + SSL cert** in its host's **Nginx Proxy Manager (NPM)** instance (for local HTTPS).
2. An explicit **OPNsense Unbound DNS Override** pointing `<hostname>.example.com` to that proxy's local IP.

---

## Traffic Flow Breakdown

### 1. Local LAN / VPN Traffic (Full Gigabit Speed)
When connected at home or via VPN:
  1. Attach the container to the host's external proxy network (`proxy` on `117-apptainer`; `npm` on `119-truenas` / `108-mail-server`) with no host `ports:` exposed.
  2. **DNS Resolution:** Client queries <a href="https://firewall.example.com/ui/unbound/overrides" target="_blank" rel="noopener noreferrer">OPNsense Unbound DNS</a> (`10.0.0.x`).
  3. **Explicit Unbound Overrides:** Individual host overrides under `example.com` resolve each service directly to its assigned local reverse proxy IP:
     * **Proxy (`117-apptainer` — <a href="https://proxy.example.com" target="_blank" rel="noopener noreferrer">10.0.0.x</a>):** General homelab apps & services.
     * **Nasproxy (`119-truenas` — <a href="https://nasproxy.example.com" target="_blank" rel="noopener noreferrer">10.0.0.x</a>):** Storage & media services.
     * **Mailproxy (`108-mail-server` — <a href="https://mailproxy.example.com" target="_blank" rel="noopener noreferrer">10.0.0.x</a>):** Webmail & autodiscover routing.
  4. **Local HTTPS:** The target **Nginx Proxy Manager (NPM)** instance terminates SSL using Let's Encrypt certificates and enforces NPM Access Lists (`Allow_Main_VPN`, etc.)—never leaving the local network or hitting ISP upload limits.
  5. **Container-to-Container OIDC (`authentik.example.com`):**
     * Because Docker bridge networks block containers on `117-apptainer` from hair-pinning to `10.0.0.x`, the `npm` container carries a `proxy` network alias (`authentik.example.com`) in its Compose stack so sibling containers resolve Authentik directly over the internal Docker bridge.
     * In NPM, `authentik.example.com` must remain set to **`Publicly Accessible`** (rather than `Allow_Main_VPN`) so container OIDC token requests from Docker's `172.x.x.x` subnet are not blocked.

### 2. External / Public Traffic (Zero Open Ports)
When away from home (off-LAN / off-VPN):
  1. **DNS Resolution:** Public DNS resolves `<name>.example.com` to Cloudflare's edge (`172.67.x.x` / `104.x.x.x`).
  2. **Cloudflare Tunnels:** Traffic enters via one of the two active **`cloudflared`** tunnel containers (`Nginx-Cloudflared`)—**Apptainer** (`117-apptainer`) or **TrueNAS** (`119-truenas`)—deployed inside each host's reverse proxy Docker Compose stack via **Arcane**, keeping all WAN ports closed on OPNsense.
  3. **Shared External Docker Networks (`proxy` & `npm`):** Both NPM and `Nginx-Cloudflared` sit on their host's shared external proxy network (`proxy` on `117-apptainer`; `npm` on `119-truenas` and `108-mail-server`) alongside backend containers—allowing tunnels and proxies to route directly by **container hostname and internal port** (e.g., `http://server:9000`, `http://cloud:80`) with no host `ports:` exposed. *(See the **[Cloudflare](https://bookstack.example.com/books/cloudflare/page/cloudflared-docker-tunnels-network-architecture)** chapter for routing details and the **[Arcane](https://bookstack.example.com/books/docker/chapter/arcane-management)** book for Compose stacks.)*
  4. **Separation of Concerns:** Cloudflare-tunneled public routes are managed strictly in <a href="https://dash.cloudflare.com/<APP_ID>/one/overview/dashboard" target="_blank" rel="noopener noreferrer">Cloudflare Zero Trust</a>.

---

## Adding a New Service Checklist
* **Step 1: Container & Local NPM Setup (Required for ALL Services):**
  1. Attach the container to the host's external proxy network (`proxy` on `117-apptainer`; `npm` on `119-truenas` / `108-mail-server`) with no host `ports:` exposed.
  2. Add the Proxy Host (`<container_name>:<internal_port>`) + SSL cert + Access List (`Allow_Main_VPN`) in the appropriate NPM instance (where the service is running):
     * <a href="https://proxy.example.com" target="_blank" rel="noopener noreferrer">Proxy (10.0.0.x)</a>
     * <a href="https://nasproxy.example.com" target="_blank" rel="noopener noreferrer">Nasproxy (10.0.0.x)</a>
     * <a href="https://mailproxy.example.com" target="_blank" rel="noopener noreferrer">Mailproxy (10.0.0.x)</a>
  3. Add an explicit Host Override in <a href="https://firewall.example.com/ui/unbound/overrides" target="_blank" rel="noopener noreferrer">OPNsense → Services → Unbound DNS → Overrides</a> pointing `<hostname>.example.com` to that proxy's IP (`10.0.0.x`, `10.0.0.x`, or `10.0.0.x`).
* **Step 2: Publicly Accessible Service (Only if Exposed via Cloudflare Tunnel):**
  1. Add the Public Hostname route (`http://<container_name>:<internal_port>`) in the <a href="https://dash.cloudflare.com/<APP_ID>/tunnels" target="_blank" rel="noopener noreferrer">Cloudflare Zero Trust Dashboard</a> under the **Apptainer** or **TrueNAS** tunnel (in addition to completing **Step 1** above so local clients stay on the gigabit LAN).

---

## Troubleshooting Stale DNS & OIDC Errors
* **Stale DNS after adding an Unbound override:**
  1. **Flush Windows DNS cache:** `ipconfig /flushdns`
  2. **Verify local resolution:** `nslookup <service>.example.com` (should return `10.0.0.x`, `10.0.0.x`, or `10.0.0.x`, not `172.67.x.x`).
  3. **Clear AdGuard DNS cache** (if applicable) rather than rebooting OPNsense.
* **`ERR_SSL_UNRECOGNIZED_NAME_ALERT` locally:** Confirm a matching Proxy Host + SSL certificate exists in the target NPM instance (`10.0.0.x`, `10.0.0.x`, or `10.0.0.x`).
* **`Could not reach the OpenID Connect provider` on local apps:** Confirm `authentik.example.com` is listed under `npm`'s `proxy` network `aliases:` on `117-apptainer` and set to **`Publicly Accessible`** in NPM.