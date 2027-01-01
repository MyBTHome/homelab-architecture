# Configured Stages

> 🔄 **Last Synced:** homelab-vm 03:15:58 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Authentik**)

## 🧩 Stages Overview

| 🎯 Bound Custom Stages | 🔗 Active Flow Bindings |
| :---: | :---: |
| **21** | 50 |

---

## ⚙️ Custom Stages

| 🏷️ Stage Name | 📦 Stage Type | 🔗 Bound Flows |
| :--- | :---: | :--- |
| **deny-enrollment** | `DENY` | `enrollment` *(Step 0)* |
| **duo-push-2fa-setup** | `AUTHENTICATOR DUO` | `duo-push-2fa` *(Step 10)* |
| **email-account-confirmation** | `EMAIL` | `enrollment` *(Step 30)* |
| **enrollment-invitation** | `INVITATION` | `enrollment-invitation` *(Step 10)* |
| **enrollment-invitation-write** | `USER WRITE` | `enrollment-invitation` *(Step 30)* |
| **Force Password Reset Prompt Stage** | `PROMPT` | `main-authentication-flow` *(Step 10)* |
| **Force Password Reset User Write Stage** | `USER WRITE` | `main-authentication-flow` *(Step 26)* |
| **ldap-authentication-login** | `USER LOGIN` | `ldap-authentication-flow` *(Step 30)* |
| **ldap-identification-stage** | `IDENTIFICATION` | `ldap-authentication-flow` *(Step 10)* |
| **main-authentication-login** | `USER LOGIN` | `passwordless-flow` *(Step 20)*<br>`main-authentication-flow` *(Step 100)*<br>`initial-setup` *(Step 100)* |
| **main-identification** | `IDENTIFICATION` | `main-authentication-flow` *(Step 5)* |
| **main-invalidation-logout** | `USER LOGOUT` | `main-invalidation-flow` *(Step 0)* |
| **main-mfa-validation** | `AUTHENTICATOR VALIDATE` | `main-authentication-flow` *(Step 20)*<br>`enrollment-invitation` *(Step 35)* |
| **main-source-enrollment-write** | `USER WRITE` | `default-source-enrollment` *(Step 1)*<br>`enrollment` *(Step 20)* |
| **Passwordless WebAuthn** | `AUTHENTICATOR VALIDATE` | `passwordless-flow` *(Step 10)* |
| **plex-enrollment-write** | `USER WRITE` | `plex-source-enrollment` *(Step 10)* |
| **rac-credentials-prompt-stage** | `PROMPT` | `rac-auth` *(Step 10)* |
| **recovery-authentication-identification** | `IDENTIFICATION` | `recovery` *(Step 0)* |
| **recovery-email** | `EMAIL` | `recovery` *(Step 10)* |
| **show-mfa-configuration-enforcement-message-stage** | `PROMPT` | `main-authentication-flow` *(Step 15)*<br>`enrollment-invitation` *(Step 31)* |
| **stage-default-oobe-password** | `PROMPT` | `initial-setup` *(Step 10)* |