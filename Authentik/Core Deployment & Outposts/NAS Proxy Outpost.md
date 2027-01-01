# NAS Proxy Outpost

**Scope:** Standalone Authentik Proxy Outpost architecture for segregated VLANs (`truenas-vm` / `NasProxy`)  
**Outpost Name:** `NAS Proxy Outpost`  
**Image:** `ghcr.io/goauthentik/proxy:<pinned-version>` (pinned to match main Authentik server release)

---

## 1. Purpose & Architecture

When reverse proxy instances sit on segregated VLANs or separate Docker hosts (such as `NAS_NPM` on `truenas-vm`), routing `auth_request` subrequests back to the main Authentik Embedded Outpost creates unnecessary firewall exposure, extra Cloudflare round-trips, and `Host` header mismatches (`404`/`500` errors).

Deploying a standalone **Proxy Outpost** container directly inside the remote proxy's Docker bridge network solves all three issues:
* **Zero Inter-VLAN Firewall Rules:** The outpost initiates a single persistent outbound HTTPS/WebSocket connection to `https://<service>.example.com` (port `443`) to fetch configuration and validate sessions—no inbound firewall holes (`9000`/`9443`) are required between VLANs.
* **Sub-Millisecond Local Auth Checks:** NPMplus talks to `http://authentik-proxy:9000` strictly over internal Docker memory (`npm_network`), eliminating Cloudflare subrequest latency and `Host` header rewriting.
* **Blast-Radius Segregation:** Each outpost only receives configuration and tokens for its assigned applications—keeping NAS/media portals completely isolated from core infrastructure on `authentik Embedded Outpost`.

---

## 2. Creating the Outpost & Proxy Providers in Authentik

1. Open the <a href="https://<service>.example.com" target="_blank" rel="noopener">Authentik Outposts Admin Portal</a> (**Applications -> Outposts -> Create**).
2. Configure the outpost settings:
   * **Name:** `NAS Proxy Outpost`
   * **Type:** `Proxy`
   * **Integration:** `---------` *(Leave blank—selecting `Local Docker connection` attempts to deploy the container on the main Authentik host instead of TrueNAS).*
   * **Applications:** Move only the applications hosted behind `NasProxy` (Lidarr, Sonarr, Radarr, Prowlarr, Bazarr, SABnzbd, qBittorrent, slskd, Mousehole, Tautulli) to **Selected Applications**. Ensure none of these are duplicated on `authentik Embedded Outpost`.
3. **Standard Flow Settings (for Proxy Providers attached to this Outpost):**
   * **Authorization flow:** Set to `default-provider-authorization-implicit-consent (Authorize Application)` so users are not prompted with a manual consent screen on every login.
   * **Authentication flow (under Advanced flow settings):** Scroll down to expand **Advanced flow settings** and set **Authentication flow** to `main-authentication-flow (Homelab Home)` so logins use your custom Homelab Home branding and MFA policies instead of the default flow.
4. Click **Create**, then click **View Deployment Info** on the Outposts table to copy `AUTHENTIK_TOKEN`.

---

## 3. Docker Compose Deployment (Managed via Arcane)

The `authentik-proxy` outpost container is defined directly inside the <a href="https://<service>.example.com/projects/<UUID>?env=<UUID>&tab=compose" target="_blank" rel="noopener">NasProxy Arcane Project</a> (running on `truenas-vm` at `/dir/fast-pool/appdata/npm`), attached to the internal `npm_network` Docker bridge alongside `NAS_NPM`.

---

## 4. Maintenance & Upgrade Rules

* **No `:latest` Tag:** Authentik froze the `:latest` image tag after release `2025.2`. Always pin `ghcr.io/goauthentik/proxy:<version>` to a specific release tag.
* **Synchronized Upgrades:** Whenever the main Authentik stack is upgraded in **Arcane**, update the `ghcr.io/goauthentik/proxy:<version>` tag in the **`NasProxy`** Arcane project to match so outpost protocol compatibility stays in sync.
* **Health Verification:** Confirm a green checkmark (`Last seen: X seconds ago`) appears next to `NAS Proxy Outpost` in the <a href="https://<service>.example.com/if/admin/outpost/outposts" target="_blank" rel="noopener">Authentik Outposts Portal</a> after redeploying.