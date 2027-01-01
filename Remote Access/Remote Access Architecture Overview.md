# Remote Access Architecture Overview

## Welcome!
This page serves as the master index for accessing **Homelab** infrastructure both locally and remotely. Standalone jump hosts (**Termix** and **Apache Guacamole**) are documented directly in this book, while identity-integrated gateways (**Authentik RAC** and **Cloudflare Access**) and hypervisor-level consoles (**Proxmox VE**) live inside their respective platform books.

---

## Access Method Matrix

| Tool / Gateway | Protocols | Access Scope | Primary Use Case | Documentation Location |
| :--- | :--- | :--- | :--- | :--- |
| **Termix** | SSH, Tunnels, Metrics | Local / VPN | Day-to-day Linux terminal access, host metrics, and quick command snippets (`docker-host`, etc.) | *[Chapter](https://<service>.example.com/books/remote-access/chapter/termix) in this Book* |
| **Apache Guacamole** | RDP, VNC, SSH | Local / SSO | Clientless browser desktop access to Windows & Ubuntu VMs (`homelab-vm`, `homelab-vm`) | *[Chapter](https://<service>.example.com/books/remote-access/chapter/apache-guacamole) in this Book* |
| **Proxmox VE Console** | noVNC, SPICE | Local / VPN | Direct hypervisor console access for VM/CT recovery, BIOS/boot troubleshooting, or high-performance SPICE desktop sessions | *See **[Console Access](https://<service>.example.com/books/proxmox/chapter/console-access)** Chapter* |
| **Authentik RAC** | SSH, RDP | SSO / Identity-Bound | Role-based remote sessions managed directly through Authentik Outposts | *See **[[Authentik (RAC)](https://<service>.example.com/books/authentik/chapter/remote-access-control-rac)]** Book* |
| **Cloudflare Access** | Browser SSH | External / Zero Trust | SSH access over Cloudflare Tunnels when VPN not available | *See **[Cloudflare Access](https://<service>.example.com/books/cloudflare/chapter/cloudflare-access)** Chapter* |

---

## Quick Decision Guide: Which Tool to Use?
* **Working on Linux servers on the LAN / WireGuard?** → Use **Termix** for fast multi-tabbed SSH, live CPU/RAM metrics, and saved snippets.
* **Need full graphical desktop access (`windows-vm` / `ubuntu-vm`)?** → Use **Apache Guacamole** for clientless RDP/VNC.
* **VM network is down, stuck at boot, or needs direct hypervisor console (`noVNC` / `SPICE`)?** → Log into **Proxmox VE** directly for local console access or Local SPICE desktop sessions.
* **Granting temporary or role-scoped access to another user?** → Use **Authentik RAC**.
* **Away from home without WireGuard active?** → Use **Cloudflare Access (SSH Browser Rendering)** via Zero Trust Authentik SSO.