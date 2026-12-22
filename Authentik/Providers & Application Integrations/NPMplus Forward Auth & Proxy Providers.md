# NPMplus Forward Auth & Proxy Providers

**Scope:** Standard Proxy Provider template, API bypass rules, and Basic Auth injection for web portals behind NPMplus  
**Applicable Outposts:** `authentik Embedded Outpost` (Core Infra) & `NAS Proxy Outpost` (`119-truenas` / `NasProxy`)  
**Default Group Policy:** `ldapadmins`

---

## 1. Standard Forward Auth Provider Setup

Use this workflow whenever onboarding a self-hosted web portal that does not natively support OIDC/OAuth2 (such as the `*Arr` suite, download clients, and admin UIs).

### Step 1: Create the Proxy Provider
1. Open the <a href="https://authentik.example.com" target="_blank" rel="noopener">Authentik Providers Portal</a> (**Applications -> Providers -> Create -> Proxy Provider**).
2. **Name:** `<App Name>_Proxy` (e.g., `Lidarr_Proxy`).
3. **Mode:** Select **Forward auth (single application)**.
4. **External host:** Enter the exact public HTTPS URL (`https://<subdomain>.example.com`).
5. **Authorization flow:** Set to `default-provider-authorization-implicit-consent (Authorize Application)`.
6. **Authentication flow (under Advanced flow settings):** Expand **Advanced flow settings** and set **Authentication flow** to `main-authentication-flow (Homelab Home)`.
7. **Unauthenticated Paths (under Advanced protocol settings):** Paste the matching API bypass regex from Section 3 so mobile apps and webhooks are not blocked by the SSO login redirect.
8. **Basic Auth Injection (Optional — e.g., Tautulli):** Only check **Send HTTP-Basic Authentication** and supply credentials if the upstream app requires an `Authorization: Basic` header (`authentik-send-basic-auth` in NPMplus).
9. Click **Create**.

### Step 2: Create the Application & Bind Permissions
1. Navigate to **Applications -> Applications -> Create**.
2. **Name & Slug:** Enter the application name (e.g., `Lidarr`).
3. **Provider:** Select `<App Name>_Proxy`.
4. **Launch URL:** `https://<subdomain>.example.com` (and upload/assign an application icon).
5. Click **Create**, then open the application's **Policy / Group / User Bindings** tab and bind the **`ldapadmins`** group so only authorized admins can authenticate.

### Step 3: Assign to the Matching Outpost
1. Navigate to **Applications -> Outposts** and edit the outpost serving that proxy host:
   * **`NAS Proxy Outpost`:** All media, download, and TrueNAS portals behind `NasProxy`.
   * **`authentik Embedded Outpost`:** Core infrastructure portals behind primary `Proxy`.
2. Move the new application into **Selected Applications** and click **Update**. *(Never assign the same application to both outposts).*

---

## 2. NPMplus Proxy Host Configuration

1. Open the proxy host in NPMplus (`Proxy` or `NasProxy`).
2. Under **Details -> Auth Request**, select:
   * **`authentik`** — Standard Forward Auth (all `*Arr` apps, SABnzbd, qBittorrent, slskd, Mousehole).
   * **`authentik-send-basic-auth`** — Apps requiring injected Basic Auth credentials (e.g., Tautulli).
3. Leave **Auth Request Upstream** blank so the host inherits the container's `AUTH_REQUEST_AUTHENTIK_UPSTREAM` environment variable.
4. Do **not** add `/outpost.goauthentik.io` snippets to **Custom Locations** or **Advanced** (NPMplus injects them automatically; manual blocks cause duplicate-location `Offline` errors).

---

## 3. API Bypass (`Unauthenticated Paths`) Reference

External API endpoints remain protected by each application's native API key while bypassing the Authentik login screen:

| Application / Stack | `Unauthenticated Paths` Regex | Notes |
| :--- | :--- | :--- |
| **Lidarr, Sonarr, Radarr, Bazarr** | `^/api([/?].*)?$` | Allows mobile apps (nzb360, LunaSea) and external webhooks. |
| **Prowlarr** | `^/api([/?].*)?$`<br>`^/[0-9]+/(api\|download).*$` | Both patterns required so indexer syncs and NZB/torrent grabs work externally. |
| **SABnzbd** | `^/api.*$` | Use `^/sabnzbd/api.*$` only if hosted under a `/sabnzbd` subpath. |
| **Tautulli** | `^/api.*$` | Allows Tautulli mobile app and notification webhooks via API key. |
| **qBittorrent** | *(Leave blank, or `^/api/v2/.*$`)* | Leave blank unless external mobile clients connect over HTTPS (`*Arr` apps connect internally via `gluetun:10095`). |
| **slskd / Mousehole** | *(Leave blank)* | Full web UI and API locked behind Authentik. |