# Code-Server & Continue AI Workbench

## Overview
**Code-Server** (`lscr.io/linuxserver/code-server:latest`) runs inside the Ollama Docker stack on **docker-host** and provides a browser-based VS Code environment paired with the **Continue** AI extension. It connects directly to the local `ollama` container (`qwen2.5-coder:7b`) over the internal `ollama` Docker network with zero external API keys.

<p class="callout info"><strong>Workflow Role:</strong> Use <strong>Code-Server + Continue</strong> when editing multi-file Ansible playbooks, Jinja2 templates, or Python automation scripts in <code><ansible-repo></code>. For Docker Compose stacks, use <strong>Open WebUI (<code>Homelab-CoPilot</code>) + Arcane</strong> directly so <code>.env</code> variables, OpenBao secrets, and immediate container redeploys stay streamlined without webhook polling delays. Arcane is not open to the public and GitHub cannot push changes to Arcane.  Perhaps in the future I'll open that up.</p>

---

## 1. Storage Paths & Container Permissions
Persistent configuration and cloned Git repositories live under `/dir/appdata/ollama-docker/code/` on `docker-host`:

| Container Path | Host Path (`docker-host`) | Purpose |
| :--- | :--- | :--- |
| `/config` | `/dir/appdata/ollama-docker/code/config` | VS Code settings, installed extensions, SSH keys (`/config/.ssh`), and Continue config (`/config/.continue`) |
| `/config/workspace` | `/dir/appdata/ollama-docker/code/config-workspace` | Cloned GitHub repositories (`<ansible-repo>`, `homelab-stacks`, `<private-backup-repo>`) |

* **Container User:** Runs internally as `abc` (home directory `/config`), mapped to the host user via `PUID` / `PGID` so all repository files retain native host ownership.

---

## 2. GitHub SSH Authentication & Cloned Repositories
To authenticate across all private repositories without per-repo Deploy Key conflicts, a dedicated Ed25519 SSH key is stored inside `/config/.ssh` and registered at the **GitHub Account** level (**Settings → SSH and GPG keys**):

```bash
# Configure Git identity inside code-server terminal
git config --global user.name "admin K"
git config --global user.email "<github-email>"

# Generate persistent container SSH key
ssh-keygen -t ed25519 -C "code-server@Homelab" -f ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub

# Verify GitHub SSH authentication
ssh -T user@example.com
```

### Workspace Repositories (`/config/workspace`)
* **`<ansible-repo>`:** Primary read/write target for editing Ansible playbooks, tasks, and Python exporters before pushing to GitHub for Semaphore.
* **`homelab-stacks`:** Local reference copy of Arcane-managed Docker Compose files (keep updated via `git pull`; deploy changes directly inside Arcane).
* **`<private-backup-repo>`:** Local reference copy of exported BookStack Markdown documentation.

---

## 3. Continue Extension Configuration
The **Continue** extension (`Continue.continue`) is installed from Open VSX and docked in the right-hand secondary sidebar.

### Configuration File (`~/.continue/config.yaml`)
Configured with a **32,homelab-vm context window (`num_ctx: 32768`)** to override Ollama's default 4,homelab-vm limit, explicit context providers (`@file`, `@tree`, `@diff`, `@terminal`, `@problems`, `@open`), and homelab DevOps rules:

```yaml
name: Local Homelab AI
version: 1.0.0
schema: v1

models:
  - name: Qwen 2.5 Coder 7B
    provider: ollama
    model: qwen2.5-coder:7b
    apiBase: http://ollama:11434
    roles:
      - chat
      - edit
      - apply
      - autocomplete
    defaultCompletionOptions:
      contextLength: 32768
      maxTokens: 4096
    requestOptions:
      extraBodyProperties:
        num_ctx: 32768

context:
  - provider: file
  - provider: tree
  - provider: diff
  - provider: terminal
  - provider: problems
  - provider: open

rules:
  - You are a senior DevOps and homelab infrastructure engineer assisting with Ansible playbooks, Docker Compose stacks, and BookStack Markdown documentation.
  - Always use Fully Qualified Collection Names (FQCNs) in Ansible tasks (e.g., ansible.builtin.copy, community.docker.docker_compose_v2) and ensure all tasks are idempotent.
  - Never hardcode passwords, API tokens, or private keys in YAML or Markdown files; reference environment variables, Ansible Vault, or secret providers instead.
  - In Docker Compose files, prefer explicit volume paths, restart policies (unless-stopped), and internal bridge networks over exposing unnecessary host ports.
  - Keep explanations concise, actionable, and formatted in clean Markdown.
```

---

## 4. Key Shortcuts & Daily Usage
* **Attach Specific Files (`@file`):** Explicitly pin target playbooks or Compose files into chat context (verify `1 context item` appears above the response).
* **Inline Code Edits (`Ctrl + I`):** Highlight a block of YAML or Python, press `Ctrl + I`, and describe the refactor to generate a live red/green inline diff (`Ctrl + Shift + Enter` to accept).
* **Commit Message Generation (`@diff`):** Reference uncommitted Git changes in chat before committing via the Source Control panel (`Ctrl + Shift + G`).
* **Toggle Terminal:** ``Ctrl + Shift + ` ``