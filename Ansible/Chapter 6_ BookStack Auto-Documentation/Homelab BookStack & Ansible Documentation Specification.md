# Homelab BookStack & Ansible Documentation Specification

Follow this exact specification when generating new Ansible documentation sync playbooks (`playbooks/sync_<service>_docs.yml`) and Jinja2 Markdown templates (`templates/<service>_*.md.j2`).

---

## 1. Template Structure & Layout Rules
1. **Top-of-File Data Prep:** Perform all `{% set %}` filtering, sorting, and lookup dictionary building silently at the top of the file before rendering any Markdown.
2. **No Page H1 Title:** BookStack automatically renders `bs_page` as the page H1 title. Start rendered output directly with the Sync Callout Banner, use `##` (with an emoji) for major sections, and `###` (with an emoji) for subsections.
3. **Exact Sync Callout Banner:** Always place this exact line at the top of the rendered Markdown:
   ```jinja2
   > 🔄 **Last Synced:** {{ ansible_date_time.date }} {{ ansible_date_time.time }} {{ ansible_date_time.tz }} via <a href="{{ semaphore_public_url }}" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**{{ semaphore_vars.task_details.template_name | default('Sync Docs - <Service>') }}**)
   ```
4. **Summary Scorecard:** Include a `## 📊 Summary` table with centered columns (`:---:`) displaying high-level counts right below the sync banner.
5. **Table Alignment & Formatting:**
   * Center-align (`:---:`) status badges, counts, ports, VLAN IDs, protocols, and boolean columns.
   * Left-align (`:---`) names, hostnames, IP/MAC addresses, and descriptions.
   * Put emojis on every `##`/`###` heading and every table column header.
   * Use em-dashes (`—`) instead of `-` or `N/A` for empty/missing fields.
   * Always include an `{%- if items | length == 0 %}` fallback row so empty sections never render a dangling table header.
6. **Status Badges:**
   * Online / Healthy / Active: `🟢 **Online**` / `🟢 **Healthy**` / `🟢 Yes`
   * Degraded / Warning: `🟡 **Degraded**`
   * Offline / Blocked / No: `🔴 **Offline**` / `🚫 **Blocked**` / `🔴 No`
   * Disabled / Inactive: `⚪ Disabled` / `⚪ Offline`
7. **BookStack HTML Sanitizer & Single-Line MACs:**
   * BookStack strips `style="..."` and `<nobr>` tags, and its CSS aggressively wraps `<code>` backtick blocks inside wide tables (6+ columns).
   * Render MAC addresses and long identifiers as **plain text** (without backticks) inside wide tables (`{{ item.mac }}`) and keep adjacent column headers concise (`🌐 IP` instead of `🌐 IP Address`) so MACs stay on a single line.
8. **ASCII Trees for Topology:** Use fenced ` ```text ` blocks with box-drawing characters (`└──`, `├──`) instead of Mermaid (BookStack does not render Mermaid natively).

---

## 2. Jinja2 Whitespace & Compatibility Rules
1. **Older Jinja2 Compatibility:** Never pass `default=...` inside a `| sort()` filter (use `| sort(attribute='name')`, never `| sort(attribute='name', default='')`).
2. **Numerical IPv4 Sorting:** Always convert IPv4 addresses into 32-bit integers before sorting so `10.0.0.x` sorts before `10.0.0.x`:
   ```jinja2
   {% set ns_items = namespace(items=[]) %}
   {% for item in raw_items %}
     {% set o = (item.ip | default('255.255.255.255')).split('.') %}
     {% set ip_num = ((o[0] | int) * 16777216) + ((o[1] | int) * 65536) + ((o[2] | int) * 256) + (o[3] | int) if (o | length == 4) else 4294967295 %}
     {% set ns_items.items = ns_items.items + [item | combine({'_ip_int': ip_num})] %}
   {% endfor %}
   {% set sorted_items = ns_items.items | sort(attribute='_ip_int') %}
   ```
3. **Table Loop Whitespace:** Always use `{%-` inside Markdown table blocks so Jinja2 does not emit blank lines that split the table, and leave one blank line before `---`:
   ```jinja2

   | 🚦 Status | 🏷️ Name | 🌐 IP | 📝 Description |
   | :---: | :--- | :--- | :--- |
   {%- if items | length == 0 %}

   | — | *No items found.* | — | — |
   {%- else %}
   {%- for item in items %}

   | {{ status_badge }} | **{{ item.name }}** | `{{ item.ip | default('—') }}` | {{ item.description | default('—') }} |
   {%- endfor %}
   {%- endif %}

   ---
   ```
4. **Preserve Newlines Outside Tables:** Use standard `{% ... %}` (without `-`) outside of tables and inside ` ```text ` blocks.

---

## 3. Ansible Playbook Rules (`playbooks/sync_<service>_docs.yml`)
1. **No Hardcoded URLs or Credentials:** Pull `<service>_url`, `<service>_username`, `<service>_password`, or `<service>_api_token` from Semaphore Variable Groups. Never define them in `vars:` or write recursive `var: "{{ var | default(...) }}"` lines.
2. **Required `vars:` Block:** Always define `bookstack_headers` in `vars:` so `publish_to_bookstack.yml` can authenticate:
   ```yaml
   - name: Sync <Service> Documentation to BookStack
     hosts: localhost
     connection: local
     gather_facts: true

     vars:
       bookstack_headers:
         Authorization: "Token {{ bookstack_token_id }}:{{ bookstack_token_secret }}"
         Content-Type: "application/json"
   ```
3. **Publishing Task Pattern:** Reuse `../tasks/publish_to_bookstack.yml` for every page and register the playbook in `playbooks/sync_all_docs.yml` (attaching the new Variable Group to `Sync Docs - All Services` in Semaphore):
   ```yaml
   - name: Publish <Page Title> to <Chapter Name>
     ansible.builtin.include_tasks: ../tasks/publish_to_bookstack.yml
     vars:
       bs_book: "<Book Name>"
       bs_chapter: "<Chapter Name>"
       bs_page: "<Page Title>"
       bs_markdown: "{{ lookup('template', playbook_dir + '/../templates/<template_name>.md.j2') }}"
   ```