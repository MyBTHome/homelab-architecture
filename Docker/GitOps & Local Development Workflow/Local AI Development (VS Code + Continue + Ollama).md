# Local AI Development (VS Code + Continue + Ollama)

Local infrastructure-as-code authoring and refactoring across **`homelab-stacks`** and **`<ansible-repo>`** is powered by **VS Code** and the **Continue** extension, connected directly to the self-hosted **Ollama** inference backend on **`docker-host`**.

---

## 1. Inference Backend Architecture (`docker-host`)

* **Host & Hardware:** `docker-host` (`10.0.0.x`) equipped with an **NVIDIA RTX 3060 (12 GB VRAM)**.
* **API Endpoint:** `http://10.0.0.x:11434` (internal LAN access only; Open WebUI remains isolated behind NPM and Authentik SSO).
* **Primary Model:** `qwen2.5-coder:7b` (~5.1 GB VRAM footprint with a 16k context window, running **100% GPU resident**).

### Ollama Docker Environment Tuning
To prevent large multi-file context windows from spilling out of the 12 GB VRAM buffer into system RAM—and to eliminate cold-load disk delays between sessions—the `ollama` container in `docker-host/ollama/compose.yaml` enforces the following runtime flags:

| Environment Variable | Value | Purpose |
| :--- | :--- | :--- |
| **`OLLAMA_HOST`** | `0.0.0.0` | Exposes the internal Ollama API on `11434` for LAN clients |
| **`OLLAMA_CONTEXT_LENGTH`** | `16384` | Sets default context ceiling to 16k tokens (prevents 32k+ VRAM spillover) |
| **`OLLAMA_FLASH_ATTENTION`** | `1` | Enables Flash Attention to lower memory usage and speed up prompt evaluation |
| **`OLLAMA_KV_CACHE_TYPE`** | `q8_0` | Quantizes the KV cache to 8-bit, halving context VRAM consumption with negligible quality loss |
| **`OLLAMA_KEEP_ALIVE`** | `24h` | Keeps `qwen2.5-coder:7b` locked in GPU VRAM so prompts stream immediately without disk reload pauses |

---

## 2. VS Code & Continue Client Setup

Continue is docked permanently in VS Code's right-hand **Secondary Side Bar** (`Ctrl+L`) alongside the standard File Explorer (`Ctrl+Shift+E`).

### Client Configuration (`~/.continue/config.yaml`)

```yaml
name: Ollama 12GB Setup
version: 1.0.0
schema: v1

models:
  - name: Qwen 2.5 Coder 7B
    provider: ollama
    model: qwen2.5-coder:7b
    apiBase: http://10.0.0.x:11434
    capabilities:
      - tool_use
    roles:
      - chat
      - edit
      - apply
    defaultCompletionOptions:
      contextLength: 16384
      maxTokens: 4096
      keepAlive: 86400
```

> **Note:** Setting `keepAlive: 86400` in `defaultCompletionOptions` prevents Continue's per-request payload from overriding Ollama's server-wide `OLLAMA_KEEP_ALIVE=24h` setting.

---

## 3. Standard Development & GitOps Workflow

1. **Pull Latest Upstream Changes:** Before editing `homelab-stacks` or `<ansible-repo>`, run **Sync / Pull** in VS Code Source Control (`Ctrl+Shift+G`) to pull any commits created by Arcane's `Commit on save` trigger.
2. **Contextualize With `@` Mentions:**
   * Use **`@Files`** or **`@Folder`** in **Chat** mode to scope questions and refactoring prompts to specific playbooks, tasks, or `compose.yaml` definitions.
   * Use **`Ctrl+I`** on highlighted YAML blocks for fast inline diffs.
   * Use **Agent** mode (`tool_use` enabled) only for multi-file inspection tasks, starting a fresh chat (`+`) when switching modes.
3. **Review Diffs & Enforce Standards:** Click **Apply** on generated YAML blocks, inspect the red/green diff in Source Control to verify compliance with **Authentik SSO & Reverse Proxy Compose Standards** (no published host ports, OpenBao secret references, and zero `.env` commits), and push to `main`.

---

## 4. Troubleshooting Quick Reference

* **Verify GPU Residency & VRAM Usage:**
  ```bash
  docker exec -it ollama ollama ps
  ```
  Confirm `PROCESSOR` reports **`100% GPU`** and `SIZE` remains well below `12288 MiB`.
* **Slow Initial Response (~40s delay):** Indicates a cold model load from storage into VRAM after container recreation; subsequent prompts will stream immediately while `UNTIL` remains active.