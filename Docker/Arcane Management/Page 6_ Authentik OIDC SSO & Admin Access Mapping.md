# Page 6: Authentik OIDC SSO & Admin Access Mapping

## Overview
Authentication to [Arcane](`https://<service>.example.com`) is handled via **OpenID Connect (OIDC)** through [Authentik](https://<service>.example.com) (`auth_server`), eliminating local password management and enforcing centralized 2FA and group-based access control.

## How Admin Role Mapping Works
1. **Authentik Group Membership:** In Authentik, administrator accounts are assigned to the **`ldapadmins`** group (**Directory -> Groups -> `ldapadmins`**).
2. **OIDC `groups` Claim (`Authentication -> OIDC`):** During login, Authentik includes the user's group memberships inside the `groups` OIDC scope/token claim sent back to Arcane.
3. **Arcane Role Assignment (`Authentication -> Role Mappings`):** Arcane evaluates the incoming `groups` claim against the rules defined under **Settings -> Authentication -> Role Mappings**. Any user belonging to **`ldapadmins`** is automatically mapped to the **Admin** role across all connected environments (`docker-host`, `TrueNAS`, `BT-Mail`).


## Authentik & Arcane OIDC Reference

## Authentik & Arcane OIDC Reference

| Setting / Parameter | Location | Configuration Value |
| :--- | :--- | :--- |
| **Provider Protocol** | Authentik (`Providers`) | OpenID Connect (OIDC) |
| **Redirect URIs (`strict`)** | Authentik (`Providers`) | `https://arcane/example.com/auth/oidc/callback`<br>`http://10.0.0.x:3552/auth/oidc/callack` |
| **Required OIDC Scopes** | Arcane (`Authentication -> OIDC`) | `openid`, `profile`, `email`, `groups` |
| **Groups Claim** | Arcane (`Authentication -> OIDC`) | `groups` |
| **Admin Group Mapping** | Arcane (`Authentication -> Role Mappings`) | `ldapadmins` -> **Admin** |
| **Client ID & Secret** | Arcane (`Authentication -> OIDC`) | *Stored in Authentik / Arcane UI* |


## Granting Admin Access to a New User
1. Open **Authentik** and navigate to **Directory -> Groups**.
2. Select **`ldapadmins`**.
3. Click **Users -> Add existing user**, select the user account, and save.
4. Have the user sign out and sign back in to `https://<service>.example.com` via **Sign in with Authentik** so a fresh OIDC token containing the `ldapadmins` group claim is issued.

<p class="callout warning"><strong>Break-Glass Local Login:</strong> Keep a local administrator account's credentials stored securely in <strong>Vaultwarden</strong> so you can still access Arcane if Authentik is offline or undergoing maintenance.</p>