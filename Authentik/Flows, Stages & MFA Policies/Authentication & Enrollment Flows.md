# Authentication & Enrollment Flows

> 🔄 **Last Synced:** homelab-vm 03:15:58 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Authentik**)

## 🔀 Flows Overview

| 📋 Total Flows in Authentik | 🎯 Documented Custom Flows |
| :---: | :---: |
| 27 | **4** |

---

## ⚙️ Key Authentication & Enrollment Flows

| 🏷️ Flow & Identifier | 🎯 Type | 📌 Assigned To | 🧩 Ordered Stages |
| :--- | :---: | :--- | :--- |
| **Enrollment**<br>`enrollment` | `enrollment` | *(Direct URL / Unbound)* | **1.** deny-enrollment<br>**2.** default-source-enrollment-prompt<br>**3.** main-source-enrollment-write<br>**4.** email-account-confirmation |
| **Enrollment Invitation**<br>`enrollment-invitation` | `enrollment` | *(Direct URL / Unbound)* | **1.** enrollment-invitation<br>**2.** default-source-enrollment-prompt<br>**3.** enrollment-invitation-write<br>**4.** show-mfa-configuration-enforcement-message-stage<br>**5.** main-mfa-validation<br>**6.** default-source-enrollment-login |
| **ldap-authentication-flow**<br>`ldap-authentication-flow` | `authentication` | 🔑 **Provider:** LDAP *(Authz)* | **1.** ldap-identification-stage<br>**2.** ldap-authentication-login |
| **Welcome to Homelab Authentik!**<br>`main-authentication-flow` | `authentication` | 🎨 **Brand:** <service>.example.com *(Auth)*<br>🔑 **Provider:** Test-Cloud_SAML *(Auth)*<br>🔑 **Provider:** SLSKD_Proxy *(Auth)*<br>🔑 **Provider:** Proxmox_OAuth *(Auth)*<br>🔑 **Provider:** Tautulli_Proxy *(Auth)*<br>🔑 **Provider:** Lidarr_Proxy *(Auth)*<br>🔑 **Provider:** Aurral_OAuth *(Auth)*<br>🔑 **Provider:** Grafana_OAuth *(Auth)*<br>🔑 **Provider:** Bazarr_Proxy *(Auth)*<br>🔑 **Provider:** Cloudflared *(Auth)*<br>🔑 **Provider:** Trilium UI *(Auth)*<br>🔑 **Provider:** Apptainer_OAuth *(Auth)*<br>🔑 **Provider:** Dockhand_OAuth *(Auth)*<br>🔑 **Provider:** Prowlarr_Proxy *(Auth)*<br>🔑 **Provider:** Immich_OAuth *(Auth)*<br>🔑 **Provider:** Book_OAuth *(Auth)*<br>🔑 **Provider:** Infisical_OAuth *(Auth)*<br>🔑 **Provider:** Mailcow_OAuth *(Auth)*<br>🔑 **Provider:** Mealie2_OAuth *(Auth)*<br>🔑 **Provider:** Calibre_OAuth *(Auth)*<br>🔑 **Provider:** Unifi Admin UI *(Auth)*<br>🔑 **Provider:** Tugtainer_OAuth *(Auth)*<br>🔑 **Provider:** Sabnzbd_Proxy *(Auth)*<br>🔑 **Provider:** Rocketchat_OAuth *(Auth)*<br>🔑 **Provider:** Vault_OAuth *(Auth)*<br>🔑 **Provider:** Nutweb_Proxy *(Auth)*<br>🔑 **Provider:** Radarr_Proxy *(Auth)*<br>🔑 **Provider:** DBGate UI *(Auth)*<br>🔑 **Provider:** Sonobarr-OAuth *(Auth)*<br>🔑 **Provider:** Booklore_OAuth *(Auth)*<br>🔑 **Provider:** Sonarr_Proxy *(Auth)*<br>🔑 **Provider:** Shelfmark_OAuth *(Auth)*<br>🔑 **Provider:** Nextcloud-OAuth *(Auth)*<br>🔑 **Provider:** Synapse_OAuth *(Auth)*<br>🔑 **Provider:** Radius *(Authz)*<br>🔑 **Provider:** Ollama_OAuth *(Auth)*<br>🔑 **Provider:** Arcane_Oauth *(Auth)*<br>🔑 **Provider:** Termix_OAuth *(Auth)*<br>🔑 **Provider:** OpenBAO_OAuth *(Auth)*<br>🔑 **Provider:** Tabby_OAuth *(Auth)*<br>🔑 **Provider:** Mealie_OAuth *(Auth)*<br>🔑 **Provider:** Jellyfin_OAuth *(Auth)*<br>🔑 **Provider:** Audiobookshelf_OAuth *(Auth)*<br>🔑 **Provider:** Guac_OAuth *(Auth)*<br>🔑 **Provider:** Bookorbit_OAuth *(Auth)*<br>🔑 **Provider:** Komodo_OAuth *(Auth)*<br>🔑 **Provider:** Mailserver_OAuth *(Auth)*<br>🔑 **Provider:** Semaphore_OAuth *(Auth)*<br>🔑 **Provider:** Bookstack_OAuth *(Auth)*<br>🔑 **Provider:** Proxy_OAuth *(Auth)*<br>🔑 **Provider:** Dispatcharr_Proxy *(Auth)*<br>🔑 **Provider:** Mousehole_Proxy *(Auth)* | **1.** main-identification<br>**2.** Force Password Reset Prompt Stage<br>**3.** show-mfa-configuration-enforcement-message-stage<br>**4.** main-mfa-validation<br>**5.** Force Password Reset User Write Stage<br>**6.** main-authentication-login |