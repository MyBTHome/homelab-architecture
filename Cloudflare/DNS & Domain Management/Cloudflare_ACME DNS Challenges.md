# Cloudflare/ACME DNS Challenges

## Authentication & API Credentials

:::info
**Security Notice:** Plaintext API tokens and keys are intentionally omitted from this documentation.
:::

All required Cloudflare API credentials (`CF_Account_ID`, `CF_Token`, `CF_Zone_ID`, and `Global_API_Key`) are stored securely in **Vault**.

* **Vault Item / Note Name:** `Cloudflare ACME API Creds`
* **Usage:** Retrieve these values when configuring automated ACME DNS-01 challenges (e.g., Certbot, Traefik, or Nginx Proxy Manager).