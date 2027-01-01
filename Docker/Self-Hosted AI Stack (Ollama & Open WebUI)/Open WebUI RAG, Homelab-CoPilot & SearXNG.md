# Open WebUI RAG, Homelab-CoPilot & SearXNG

## Overview
**[Open WebUI](https://<service>.example.com)** acts as the primary conversational interface for the homelab. By pairing a local vector Knowledge Base (`Homelab BookStack`) with a custom model preset (`Homelab-CoPilot`) and a private **SearXNG** metasearch engine over the internal `ollama` Docker network, the assistant answers infrastructure questions using real homelab topology, Compose conventions, and Ansible workflows without requiring manual context injection.

<p class="callout info"><strong>Automated Wiki Sync Pipeline:</strong> The <code>Homelab BookStack</code> Knowledge Base is automatically refreshed every night at <code>3:30 AM</code> via Semaphore. For full playbook and Python sync details, see <strong>Ansible → <a href="/books/ansible/page/bookstack-github-backup-sync">Bookstack Github Backup Sync</a></strong>.</p>

---

## 1. Document & Embedding Configuration
Configured under **Admin Settings → Documents**:

| Setting | Value | Notes |
| :--- | :--- | :--- |
| **Embedding Model Engine** | `Ollama` | Communicates over the `ollama` Docker network |
| **API Base URL** | `http://ollama:11434` | Direct container-to-container routing |
| **Embedding Model** | `nomic-embed-text:latest` | Must include `:latest` tag to match local Ollama registry |
| **Markdown Header Text Splitter** | `Enabled` | Splits BookStack `.md` pages cleanly by headings |
| **Chunk Size / Overlap** | `1000` / `100` | Preserves context across section boundaries |
| **Async Embedding Processing** | `Off` | Forces synchronous embedding so API uploads complete before attaching to the Knowledge Base |

### API Key & Authentication Settings
Configured under **Admin Settings → General → Authentication**:
* **API Keys:** `Enabled` (used by `export_bookstack_to_git.py` via `OPEN_WEBUI_API_KEY`, stored in OpenBao at `<org>/<repo>`).
* **API Key Endpoint Restrictions:** `Disabled` (allows automated `/api/v1/knowledge/.../reset`, `/api/v1/files/`, and `/file/add` calls).

---

## 2. Knowledge Base & Automated Sync (`Homelab BookStack`)
* **Knowledge Base Name:** `Homelab BookStack`
* **Knowledge Base UUID:** `<UUID>`
* **Sync Mechanism:** During the nightly `backup_bookstack_github.yml` Semaphore run, `export_bookstack_to_git.py` resets the Knowledge Base, deletes stale `.md` files from Open WebUI's global file store, skips empty placeholder pages (`< 10` bytes), and uploads every exported BookStack page with `?process=true&process_in_background=false`.

---

## 3. Custom Model Preset: `Homelab-CoPilot`
Configured under **Workspace → Models** so every chat automatically searches the BookStack Knowledge Base:

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Base Model** | `qwen3.5:9b` | Strong multi-document reasoning and RAG synthesis within 12 GB VRAM |
| **Knowledge** | `Homelab BookStack` | Automatically attaches the full wiki to every prompt |
| **Context Length (`num_ctx`)** | `16384` | Prevents truncation when retrieving multiple BookStack pages |
| **Max Tokens (`max_tokens`)** | `4096` | Ensures sufficient output budget after `<think>` reasoning and tool calls |

### System Prompt
```text
You are my homelab infrastructure co-pilot. Always search the attached Homelab BookStack knowledge base first for my exact network topology, IP addresses, Docker Compose stacks, OpenBao secrets, and Ansible setup before answering. Cite which document you pulled details from. Run at most 2 knowledge searches per question before reading the top files and writing your final answer.
```

---

## 4. Private Metasearch Integration (`SearXNG`)
Open WebUI connects to the local `ollama-searxng` container over the internal `ollama` Docker network so live web lookups (image tags, upstream docs, release notes) run without tracking or API rate limits.

* **Host Configuration Directory (`docker-host`):** `/dir/appdata/ollama-docker/searxng`

### Open WebUI Web Search Settings (**Admin Settings → Web Search**)
* **Enable Web Search:** `On`
* **Web Search Engine:** `searxng`
* **Searxng Query URL:** `http://ollama-searxng:8080/search?q=<query>&format=json`

### SearXNG Configuration (`/dir/appdata/ollama-docker/searxng/settings.yml`)
Key settings required for Open WebUI compatibility (`json` output enabled, internal limiter/bot detection disabled for burst queries, and Valkey caching):

```yaml
server:
  port: 8080
  bind_address: "0.0.0.0"
  secret_key: "" # Injected via environment variable
  limiter: false
  image_proxy: true

valkey:
  url: "redis://ollama-searxng-redis:6379/0"

search:
  safe_search: 0
  autocomplete: ""
  default_lang: ""
  formats:
    - html
    - json
  suspended_times:
    SearxEngineAccessDenied: 86400
    SearxEngineCaptcha: 86400
    SearxEngineTooManyRequests: 3600

engines:
  - name: google
    disabled: true
  - name: bing
    disabled: true
  - name: mojeek
    disabled: true
  - name: brave
    disabled: true
  - name: braveapi
    engine: braveapi
    api_key: "" # Injected via environment variable
    disabled: false
    weight: 1.0
  - name: duckduckgo
    disabled: false
    weight: 0.8
  - name: qwant
    disabled: false
    weight: 1.0
  - name: wikipedia
    disabled: false

botdetection:
  ip_limit:
    link_token: <REDACTED>
    block_ip: false
```