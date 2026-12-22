# Recommended Pages

Recommended Pages Inside This Chapter

Breaking the setup into three focused pages makes it super easy to follow when building or troubleshooting an endpoint:
1. Tunnel Public Hostname & SSH Service Routing: Configuring the cloudflared tunnel route (ssh://<LOCAL_IP>:22) and assigning the external subdomain (e.g., ://Homelab.com).
2. Access Application & Browser Rendering Setup: Creating the Self-Hosted Application in Cloudflare Zero Trust, binding your Authentik OIDC login method + access policies, and enabling Browser Rendering (SSH) under Additional Settings.
3. Host SSH Trust & Short-Lived Certificates (Optional): Configuring the target Linux server to trust Cloudflare's SSH CA public key (or standard key/password auth) for seamless browser terminal logins.