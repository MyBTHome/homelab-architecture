# MyBTHome — Building, Automating & Owning My Infrastructure

Welcome to **MyBTHome**. What started as a curiosity for self-hosting and tinkering with Linux has grown into a full-scale, production-grade homelab—and a place where I continuously test, break, automate, and refine enterprise infrastructure concepts on my own hardware.

I’m sharing this repository publicly because I believe the best way to learn IT is to **build things from scratch, write down what worked (and what broke), and share it**. Whether you’re a fellow homelabber troubleshooting a reverse proxy, a sysadmin curious about how I schedule automated Ansible patching waves through Semaphore UI, or just someone exploring self-hosted infrastructure, I hope you find something useful here.

---

## Why I Build This Way

* **Curiosity Over Shortcuts:** Anyone can spin up a single container with default settings. I wanted to understand how the pieces actually talk to each other—how VLANs isolate internal traffic, how SSO and LDAP unify logins across dozens of apps, how scheduled Ansible playbooks patch hosts in waves without knocking everything offline at once, and how offsite backups survive a worst-case failure.
* **Automation as a Habit:** If I have to configure, patch, or back up something more than twice, I write an Ansible playbook for it. From scheduled Monday/Wednesday patching waves in **Semaphore UI** to targeted incremental backups with `proxmox-backup-client`, my goal is predictable maintenance without having to SSH into every box by hand.
* **Living Documentation (Work in Progress):** Great infrastructure isn't finished until it's documented. I strive to document every service, workflow, and recovery procedure in my environment—though it is **far** from complete and continues to grow as I find my rhythm with **BookStack**. Rather than writing generic tutorials from scratch, I share sanitized versions of my actual internal runbooks synced automatically to GitHub.

---

## Inside the Stack

* **Compute & Virtualization:** A 3-node **Proxmox VE** cluster (`pve-node-01`, `pve-node-02`, `pve-node-03`) running Ubuntu/Debian VMs, Windows 11 VMs, and Linux LXC containers, backed by **TrueNAS** NFS shared storage.
* **Resilient 3-Tier Backups:** Automated **Proxmox Backup Server** replication (`pbs-primary` → `pbs-secondary` → `pbs-offsite` over **WireGuard**), paired with custom Ansible-scheduled incremental client backups to optimize storage and transfer windows.
* **GitOps & Configuration Management:** Version-controlled **Ansible** playbooks and **Docker Compose** stacks hosted on GitHub and executed via **Semaphore UI**—handling monthly patch waves, SSL/TLS certificate renewals, OIDC user syncs, and infrastructure state documentation.
* **Container Ecosystem (~80 Containers):** Centralized multi-host container management with **Arcane** (tracking image updates and CVE risk scores), running **Authentik** (SSO/OIDC & LDAP), **Apache Guacamole** & **Termix** (SSH/RDP bastion), **Mailcow**, **Nextcloud + OnlyOffice**, **Vaultwarden**, **BookStack**, **Nginx Proxy Manager (NPMplus)**, **UniFi Network Server**, **Plex**, and **PostgreSQL / MariaDB / MongoDB / Redis**.
* **Network & Zero-Trust Security:** **OPNsense** firewall with segmented VLANs, **Suricata** IDS/IPS, **CrowdSec**, **Unbound DNS** (DNS-over-TLS), **AdGuard Home** DNS filters, **WireGuard** VPN, and **Cloudflare Tunnels / Zero Trust**.
* **Observability & Power Protection:** **Prometheus**, **Grafana** (`prometheus-pve-exporter` + `node_exporter`), and **NUT (Network UPS Tools)** keeping eyes on cluster health, storage, and UPS battery runtime.

---

## Infrastructure Architecture

```mermaid
flowchart TB
    Internet((Internet / Remote Users))

    subgraph Edge["Edge & Firewall"]
        CF["Cloudflare Edge<br/>(DNS / WAF / Zero Trust)"]
        OPNsense["OPNsense Firewall<br/>(VLAN Segmentation & CrowdSec LAPI)"]
    end

    subgraph CoreVLAN["Core Services VLAN"]
        CoreTunnel["cloudflared Connector<br/>(Core Docker)"]
        CoreNPM["Core NPMplus<br/>(Internal Reverse Proxy)"]
        Authentik["Authentik IdP<br/>(SSO / MFA / WebAuthn / LDAP)"]
        DNS["Unbound & AdGuard Home<br/>(DoT & Split-Horizon DNS)"]
        Semaphore["Ansible Semaphore<br/>(Orchestration & Automated Sync)"]
        Monitoring["Prometheus, Grafana & NUT<br/>(Metrics, Alerts & UPS Power)"]
    end

    subgraph DMZ["DMZ VLAN"]
        MailNPM["Mail Server NPMplus<br/>(DMZ Reverse Proxy & Outpost)"]
        Mailcow["Mailcow Suite<br/>(Self-Hosted Email)"]
    end

    subgraph Compute["Proxmox VE Cluster (3 Nodes)"]
        PVE1["pve-node-01"]
        PVE2["pve-node-02"]
        PVE3["pve-node-03"]
    end

    subgraph Storage["Storage, Backup & Media VLAN"]
        NasTunnel["cloudflared Connector<br/>(TrueNAS Docker)"]
        NasNPM["TrueNAS NPMplus<br/>(Storage Reverse Proxy & Outpost)"]
        TrueNAS["TrueNAS<br/>(NFS Shared Storage & Nextcloud)"]
        Plex["Plex Media Server<br/>(Hosted on TrueNAS)"]
        PBS["Proxmox Backup Server<br/>(pbs-primary / pbs-secondary / pbs-offsite)"]
    end

    Internet --> CF
    Internet --> OPNsense

    CF <-->|Zero-Trust Tunnel| CoreTunnel
    CF <-->|Zero-Trust Tunnel| NasTunnel

    OPNsense -->|Port 443| MailNPM
    OPNsense <--> DNS

    CoreTunnel --> CoreNPM
    CoreNPM <--> Authentik
    CoreNPM --> Semaphore
    CoreNPM --> Monitoring

    MailNPM <-->|Outpost Auth| Authentik
    MailNPM --> Mailcow
    MailNPM -->|Proxies Plex| Plex

    NasTunnel --> NasNPM
    NasNPM <-->|Outpost Auth| Authentik
    NasNPM --> TrueNAS

    Compute --- Storage
    Compute -.->|Encrypted Backups| PBS
    Semaphore -.->|SSH & API Automation| Compute
    Monitoring -.->|Scrapes Telemetry| Compute
```

## Automated Documentation Pipeline

```mermaid
flowchart LR
    BookStack["BookStack Wiki<br/>(Source of Truth)"]
    Semaphore["Ansible Semaphore<br/>(Scheduled Daily Job)"]
    Exporter["Python API Exporter<br/>(UTF-8 Markdown + Assets)"]
    PrivateRepo[("Private GitHub Repo<br/>(Full-Fidelity Backup)")]
    Sanitizer["Python Sanitizer Engine<br/>(Regex + JSON Alias Rules)"]
    Audit{"Pre-Push<br/>Leak Audit<br/>(grep Gate)"}
    PublicRepo[("Public Portfolio Repo<br/>(homelab-architecture)")]
    Alert["HTML Email Report<br/>(SMTP Status & Logs)"]

    Semaphore -->|Triggers| Exporter
    BookStack -->|REST API| Exporter
    Exporter -->|Full Markdown + Images| PrivateRepo
    Exporter -->|Raw Markdown| Sanitizer
    Sanitizer -->|Scrubbed Markdown| Audit
    Audit -->|Pass| PublicRepo
    Audit -->|Fail: Block Push| Alert
    PublicRepo --> Alert
```

## Explore the Guides & Runbooks

*(Browse the folders above to dive into specific walkthroughs, architecture notes, and sanitized configuration examples—new guides are added as the lab evolves.)*

---

## Let's Connect

Self-hosting and infrastructure automation are huge passions of mine, though I also work full-time in IT and have a busy family life—so updates and replies here happen around real-world priorities. That said, I genuinely enjoy talking shop about systems administration, self-hosting, automation workflows, and homelab architecture, and I’ll always do my best to jump into conversations and share what I’ve learned when time allows.

* **LinkedIn:** [LinkedIn](https://www.linkedin.com/in/brett-knowles-b45992166)
* **GitHub Organization:** [MyBTHome](https://github.com/MyBTHome)

---

> **Disclaimer:** All open-source projects, software names, and trademarks referenced across this repository belong to their respective maintainers and owners. These guides represent my personal deployment notes, automation workflows, and homelab experiences shared for educational and professional portfolio purposes, and are not affiliated with or endorsed by any upstream project.
