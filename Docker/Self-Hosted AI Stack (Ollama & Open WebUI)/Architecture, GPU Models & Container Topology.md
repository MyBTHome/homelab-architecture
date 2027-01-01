# Architecture, GPU Models & Container Topology

## Overview
The self-hosted AI stack runs on the **docker-host** Docker host and provides local, private LLM inference, Retrieval-Augmented Generation (RAG) grounded in the homelab BookStack wiki, private metasearch, and AI-assisted code editing. All containers are managed via **Arcane** with secrets injected from **OpenBao** and zero public exposure of internal inference APIs.

<p class="callout info"><strong>Compose Stack Reference:</strong> For the full Docker Compose definition, environment variables, and OpenBao secret mappings for this stack, see <strong>Docker → docker-host Stacks → <a href="/books/docker/page/ollama">Ollama</a></strong>.</p>

---

## Hardware & VRAM Allocation
* **Host:** `docker-host`
* **GPU:** NVIDIA RTX 3060 (12 GB VRAM)
* **Concurrency Behavior:** Ollama loads one active inference model into VRAM at a time and automatically unloads idle models after `OLLAMA_KEEP_ALIVE` expires. Embedding requests (`nomic-embed-text:latest`) occupy ~300 MB and coexist cleanly alongside primary chat or coding models.

---

## Container Inventory & Storage Paths
All persistent data resides under `/dir/appdata/ollama-docker/` on `docker-host`:

| Service / Container | Image | Purpose | Persistent Host Path |
| :--- | :--- | :--- | :--- |
| **`ollama`** | `ollama/ollama:latest` | Core GPU LLM inference and embedding engine (`:11434`) | `/dir/appdata/ollama-docker/ollama` |
| **`ollama-webui`** | `ghcr.io/open-webui/open-webui:main` | Chat UI, RAG Knowledge Base, and `Homelab-CoPilot` interface | `/dir/appdata/ollama-docker/webui` |
| **`ollama-searxng`** | `searxng/searxng:latest` | Private JSON metasearch backend for Open WebUI | `/dir/appdata/ollama-docker/searxng` |
| **`ollama-searxng-redis`** | `valkey/valkey:8-alpine` | In-memory cache/rate-limit store for SearXNG | Internal / ephemeral |
| **`code-server`** | `lscr.io/linuxserver/code-server:latest` | Browser-based VS Code workbench with Continue extension | `/dir/appdata/ollama-docker/code/config`<br>`/dir/appdata/ollama-docker/code/config-workspace` |

---

## Network Topology & Exposure
* **Internal Bridge Communication:** `ollama-webui`, `code-server`, and `ollama-searxng` communicate with `ollama` strictly over the internal Docker bridge network (`http://ollama:11434` and `http://ollama-searxng:8080`). Port `11434` is **not** exposed to the LAN or WAN.
* **Reverse Proxy Access:** User-facing web interfaces (`https://example.com` for Open WebUI and `code-server`) are routed internally through **NPMplus** and protected by **Authentik** SSO.
* **Outbound-Only Sync:** `code-server` authenticates to GitHub outbound over SSH (`user@example.com`), requiring no inbound firewall rules or webhooks.

---

## Installed Ollama Models & Roles

| Model Tag | Parameters / Size | Primary Role | Where Used |
| :--- | :--- | :--- | :--- |
| **`qwen3.5:9b`** | ~9.0B (~6.6 GB) | General reasoning, architecture planning, and multi-document BookStack RAG synthesis | Open WebUI (`Homelab-CoPilot`) |
| **`qwen2.5-coder:7b`** | ~7.6B (~4.7 GB) | YAML/Python/Ansible generation, inline diffs (`Ctrl + I`), and autocomplete | `code-server` (Continue extension) |
| **`qwen3-vl:8b`** | ~8.0B (~6.1 GB) | Vision-language OCR and image-to-structured-recipe extraction | Mealie (Recipe importer) |
| **`llama3.1:8b`** | ~8.0B (~4.9 GB) | Fast general-purpose conversational fallback | Open WebUI |
| **`nomic-embed-text:latest`** | ~137M (~275 MB) | Vector embeddings for BookStack Markdown chunking | Open WebUI RAG Engine |

---

## Common Maintenance Commands (`docker-host-cli`)
```bash
# List currently pulled models
docker exec -it ollama ollama list

# Check which model is actively loaded in GPU VRAM
docker exec -it ollama ollama ps

# Pull or update a model
docker exec -it ollama ollama pull qwen3.5:9b

# Remove an unused model to reclaim disk space
docker exec -it ollama ollama rm <model-tag>
```