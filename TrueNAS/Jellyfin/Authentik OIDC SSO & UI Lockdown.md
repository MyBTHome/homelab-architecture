# Authentik OIDC SSO & UI Lockdown

Authentication for `Jellyfin` is handled via Authentik OIDC using the community SSO plugin, with the native Jellyfin login form hidden via CSS to enforce SSO-only access.

## Plugin Installation
* **Repository Name:** `Community SSO`
* **Repository URL:** [k0lin Jellyfin SSO](http://github.com/K0lin/jellyfin-plugin-sso)
* **Plugin:** `SSO Authentication` (`k0lin/jellyfin-plugin-sso`)

## Authentik Configuration
* **Provider Type:** OAuth2/OpenID Provider (`Confidential`)
* **Redirect URI (Strict):** `https://<service>.example.com/sso/OID/Authentik`
* **Launch URL:** `https://<service>.example.com/sso/OID/start/Authentik`

## Jellyfin SSO Plugin Settings
1. Navigate to **Dashboard > Plugins > My Plugins > SSO Authentication**.
2. Configure the OpenID provider:
   * **Name of OID Provider:** `authentik`
   * **OID Endpoint:** `https://<service>.example.com/application/o/jellyfin/.well-known/openid-configuration`
   * **Scheme Override:** `https` *(required behind NPMplus to prevent `http://` redirect mismatches)*
   * **Enable Authorization By Plugin:** Checked
   * **Roles / Admin Roles:** Mapped to Authentik user and admin groups
3. Under **Dashboard > Networking**, ensure NPMplus's IP/subnet is listed in **Known Proxies** so `X-Forwarded-Proto` headers are trusted.

## Login Button & CSS Lockdown
* **Login Disclaimer (Branding):** Renders the Authentik OIDC trigger button:
  ```html
  <form action="https://<service>.example.com/sso/OID/start/Authentik">
    <button class="raised block emby-button button-submit">
      Sign in with Authentik
    </button>
  </form>
  ```
* **Custom CSS (Dashboard > General > Branding):**
  ```css
  .manualLoginForm, .btnForgotPassword {
    display: none !important;
  }
  ```

## Break-Glass Admin Access
If Authentik is unreachable and local admin login is required:
1. Open browser DevTools (`F12`) on the Jellyfin login page and temporarily disable the custom CSS hiding the login form (or access Jellyfin directly via its local port `http://<truenas-ip>:8096` if exposed, or temporarily clear `<CustomCss>` in `/dir/fast-pool/appdata/jelly/config/branding.xml` and restart the container).
2. Sign in with the local fallback admin account.