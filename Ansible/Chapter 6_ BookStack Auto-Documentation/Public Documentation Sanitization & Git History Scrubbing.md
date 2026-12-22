# Public Documentation Sanitization & Git History Scrubbing

🛡️ **Scope:** Public Documentation Hygiene, Leak Auditing & Git History Remediation  
**Pipeline Script:** `files/sanitize_bookstack_export.py` (in <a href="https://github.com" target="_blank" rel="noopener noreferrer">homelab-ansible</a>)  
**Local Staging Directory:** `/path/to/local/staging`  
**Target Repository:** <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub/<public-portfolio-repo></a> (Public)

---

## 📋 Concept & Design Philosophy

Publishing real internal documentation publicly requires balancing two competing goals: **zero leakage of sensitive infrastructure details** and **high readability for visitors**. Rather than trying to redact raw live state dumps with ugly `[REDACTED]` tags—which frequently break when new users, devices, or tunnel UUIDs are added—this pipeline uses a four-layer defense-in-depth approach:

1. **Exclude Live State Dumps Entirely:** Auto-synced inventory pages (user directories, DNS records, live VM/port tables, Wi-Fi SSIDs, and client lists) change constantly and carry the highest PII/security risk. Excluding them by keyword keeps the public repository focused purely on reusable architecture guides and runbooks.
2. **Use Readable Lab Aliases Instead of Redaction Markers:** Internal hostnames (`pve-node-01`, `pve-node-02`, `pve-node-03`, `pbs-primary`) and domains (`example.com`) are mapped to clean, consistent aliases (`pve-node-01`, `pve-node-02`, `pve-node-03`, `pbs-primary`, `example.com`) across both file contents and directory/file names so configuration snippets remain easy to follow.
3. **Strip All Binary Media:** Screenshots often inadvertently capture browser URLs, IP addresses, or usernames that text regex cannot inspect. All binary image files are omitted and replaced with clean Markdown blockquotes (`> *[Image placeholder]*`).
4. **Scrub Technical Identifiers & Secrets:** Automated regex rules mask RFC1918 private IPs (`10.0.0.x.x`), known public WAN IPs (`<PUBLIC_IP>`), MAC addresses (`2001:db8::1`—including corrupted zero-width mojibake separators), UUIDs, email addresses, and credentials across YAML, `.env`, config files, and quoted JSON blocks (`<REDACTED>` / `<REDACTED_KEY>`).

---

## ⚙️ Sanitization Layers (`files/sanitize_bookstack_export.py`)

| 🛡️ Layer | 🔧 Mechanism | 🎯 What It Protects |
| :--- | :--- | :--- |
| **1. Title & Folder Filtering** | `SKIP_NAME_KEYWORDS` tuple | Skips `directory`, `dns records`, `inventory & status`, `vm & lxc inventory`, `hosts & ssl inventory`, `tunnel routes`, `outposts inventory`, `endpoints inventory`, `client management`, `auto-synced reference`, `ssids`, `backup status`, `credentials`, `onboarding`, scratch pages, and `readme.md`. |
| **2. Per-Page Inline Opt-Out** | `&lt;!-- PRIVATE --&gt;` HTML comment | Placing `&lt;!-- PRIVATE --&gt;` anywhere in a BookStack page causes the sanitizer to skip that entire page silently while remaining invisible in BookStack's UI. |
| **3. Readable Alias Mapping** | `ALIAS_MAP` ordered regex list | Converts internal domains, Cloudflare Access URLs, and hostnames (`pve-node-01` → `pve-node-01`, `proxmox-cluster` → `proxmox-cluster`, `Homelab` → `Homelab`) before general scrubbing runs. |
| **4. Pattern & Secret Scrubbing** | `SCRUB_RULES` regex list | Replaces image tags with text placeholders; masks RFC1918 IPs, public WAN IPs, MACs, UUIDs, hex app IDs, emails, and key-value secrets (`password`, `secret`, `token`, `api_key`, `client_id`, `cookie_hash`, `cookie_encryption`, `access_key_encryption`, and base64/PEM keys). |

---

## 🧪 Safe Dry-Run Testing & Leak Auditing

Before enabling `push_public: true` after major rule changes, run `Push Bookstack to Github` with **`push_public: false`**. This builds `/path/to/local/staging` locally without touching GitHub, allowing you to audit the output on the Semaphore control node:

```bash
# 1. Scan for leftover personal terms, domains, public WAN IPs, or internal hostnames
grep -rnE -i "homelab\.net|Homelab|labuser|admin|pve-node-02|pve-node-01|pve-node-03|pbs-primary|pbs-offsite|cloudflareaccess|cfargotunnel|proxmox-cluster|Homelab|24\.178\.16\.193|72\.51\.58\.45|143\.244\.159\.9" /path/to/local/staging/

# 2. Scan for unmasked RFC1918 private IPv4 addresses (ignoring intentional 10.0.0.x.x placeholders)
grep -rnE "\b(10|172\.(1[6-9]|2[0-9]|3[01])|192\.168)\.[0-9]{1,3}\.[0-9]{1,3}\b" /path/to/local/staging/ | grep -v "10\.0\.0\.x"

# 3. High-entropy token/key scan (flags unbroken 32+ character strings across all files)
grep -rnE "[A-Za-z0-9+/=_-]{32,}" /path/to/local/staging/ | grep -vE "(https?://|sha256:|REDACTED|APP_ID|TUNNEL_UUID|example\.com)"

# 4. Confirm zero binary image files were copied into the staging directory
find /path/to/local/staging/ -type f  -iname "*.png" -o -iname "*.jpg" -o -iname "*.jpeg" -o -iname "*.gif" -o -iname "*.webp" 
```

---

## 🚨 Emergency Procedure: Scrubbing & Squashing Public Git History

Standard `git commit` updates remove sensitive text from the *latest* view of a file, **but the old values remain visible in GitHub's commit history diffs**. If sensitive data ever reaches `Homelab/<public-portfolio-repo>` before a sanitization rule is updated, follow this procedure immediately:

### Step 1: Patch the Sanitizer & Refresh Local Staging
1. Update `files/sanitize_bookstack_export.py` in `Homelab/homelab-ansible` with the new exclusion keyword or regex pattern and commit the change.
2. Run `Push Bookstack to Github` in Semaphore so `/path/to/local/staging` updates with the scrubbed files.
3. Run the `grep` audit commands above on `/path/to/local/staging/` to confirm the sensitive string is completely gone.

### Step 2: Squash History into an Orphan Root Commit & Force-Push
SSH into the Semaphore control node (`root@semaphore`) and execute these commands one line at a time to replace the entire commit history on `main` with a single clean root commit:

```bash
cd /path/to/local/staging
git checkout --orphan clean_main
git add -A
git commit -m "Initial public documentation release"
git branch -D main
git branch -m main
GIT_SSH_COMMAND="ssh -i ~/.ssh/<DEPLOY_KEY> -o IdentitiesOnly=yes" git push -f origin main
```

### Step 3: Verify & Rotate (If Applicable)
1. Refresh <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub/<public-portfolio-repo></a> and check **Commits** to confirm only **1 Commit** (`Initial public documentation release`) exists with no prior history.
2. If an active password, API token, or encryption key was exposed prior to squashing, rotate that credential on the affected service immediately as a precaution against automated real-time GitHub event scrapers.