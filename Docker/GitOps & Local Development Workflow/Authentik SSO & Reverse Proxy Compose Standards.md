# Authentik SSO & Reverse Proxy Compose Standards

Applications placed behind **Authentik Forward Auth** (`NAS Proxy Outpost` or `authentik Embedded Outpost`) follow strict Compose and `.env` conventions to eliminate double logins while preventing direct LAN/VLAN bypasses:

* **No Published Host Ports:** Keep `ports:` commented out on any container whose built-in authentication is disabled. Traffic must enter exclusively through `NAS_NPM` (`npm` bridge network) after Authentik session validation.
* **Parameterized Allowed Hosts:** Define `MY_DOMAIN=example.com` once in the Arcane project's `.env` file and interpolate `<APP>__SERVER__ALLOWEDHOSTS=<app>,<app>.${MY_DOMAIN}` inside `compose.yaml` so both internal container-to-container API calls and external reverse-proxy requests pass DNS rebinding checks.
* **Native Auth Bypass Variables:**
  * **Sonarr, Radarr, Lidarr, Prowlarr:** `<APP>__AUTH__METHOD=External` + `<APP>__SERVER__ALLOWEDHOSTS=<app>,<app>.${MY_DOMAIN}`
  * **slskd:** `SLSKD_NO_AUTH=true`
  * **Mousehole:** Omit `MOUSEHOLE_AUTH_PASSWORD` and set `MOUSEHOLE_INSECURE_ALLOW_NO_AUTH=true`
* **Synchronized Outpost Upgrades (Arcane):** Whenever upgrading the primary Authentik stack in Arcane, bump `ghcr.io/goauthentik/proxy:<version>` in the `NasProxy` Arcane project to the exact same release tag (the `:latest` tag is frozen).