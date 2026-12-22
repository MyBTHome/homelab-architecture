# Adding a New Service Doc Sync

Follow these steps whenever a new service documentation playbook is created and needs to be included in the nightly automated BookStack sync.

:::info
**Important:** Never assign individual schedules to standalone sync tasks. All automated documentation syncs run sequentially through the single **Sync Docs - All Services** master schedule (`15 3 * * *`) to prevent concurrent Git clone collisions and overnight DNS conflicts.
:::

## Prerequisites
* The new service playbook (e.g., `playbooks/sync_<service>_docs.yml`) is written, tested, and pushed to the `main` branch of `homelab-ansible`.
* A corresponding Variable Group (e.g., `<Service> API`) containing the necessary API tokens and URLs has been created in Semaphore under **Variable Groups**.
[> *[Image placeholder: image-1796868197000.png]*](https://bookstack.example.com/uploads/images/gallery/2026-12/image-1796868197000.png)

---

## Step 1: Add the Playbook to the Master Sync File (GitHub)
Add the new playbook to the master import file so it runs sequentially during the nightly job.

1. Open <a href="https://github.com/Homelab/homelab-ansible/blob/main/playbooks/sync_all_docs.yml" target="_blank" rel="noopener noreferrer"><code>playbooks/sync_all_docs.yml</code></a> in the <code>homelab-ansible</code> repository.
2. Append an `import_playbook` block for the new service at the bottom of the file:
   ```yaml
   - name: Sync <Service Name> Documentation
     ansible.builtin.import_playbook: sync_<service>_docs.yml
   ```
3. Commit and push the changes to the `main` branch.
[> *[Image placeholder: image-1796868381195.png]*](https://bookstack.example.com/uploads/images/gallery/2026-12/image-1796868381195.png)[> *[Image placeholder: image-1796868344965.png]*](https://bookstack.example.com/uploads/images/gallery/2026-12/image-1796868344965.png)

---

## Step 2: Attach the API Credentials in Semaphore
Ensure the master task has access to the new service's API variables.

1. 1. Log in to Semaphore and navigate to <a href="https://ansible.example.com/project/1/views/1/templates" target="_blank" rel="noopener noreferrer"><strong>Task Templates</strong></a>.
2. Open **Sync Docs - All Services** and click **Edit** (pencil icon).
3. Under **Variable Groups**, select and add the new `<Service> API` group.
4. *(Optional)* If the new playbook targets specific inventory hosts rather than `localhost`, verify that those hosts exist in the selected inventory (`Homelab Proxmox Nodes`).
5. Click **Save**.

---

## Step 3: Verify

:::warning
**No Email Notifications:** Automated doc sync tasks do **not** have email alerts or failure notifications configured. Always manually run and verify a new sync before adding it to the nightly schedule, otherwise silent failures will go unnoticed.
:::

1. Create a standalone template (e.g., `Sync Docs - <Service>`) **without a schedule** so you can run this specific sync manually during testing.
2. Manually trigger **Sync Docs - \<Service\>** once to verify the new playbook executes cleanly and populates the expected page in BookStack.