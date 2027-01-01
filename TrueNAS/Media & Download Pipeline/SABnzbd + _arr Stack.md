# SABnzbd + *arr Stack

## Architecture Overview
- **Host / Storage:** TrueNAS VM (`truenas-vm` on Proxmox `pve-node-03`)
- **Active Download Scratchpad:** `/dir/fast-pool/downloads` (High-IOPS NVMe dataset, mapped to `/downloads` inside containers)
- **Media Library Storage:** `/dir/storage/media` is mounted to `/data` (Bulk pool dataset for imported Movies, TV Shows, Music, Books, and Audiobooks)

---

## Directory & Category Mapping
SABnzbd routes incoming Usenet jobs based on lowercase category tags passed by the *arr stack:

| Service | SABnzbd Category | SABnzbd Folder Path | Post-Processing |
| :--- | :--- | :--- | :--- |
| **Sonarr** | `shows` | `/downloads/Shows` | `+Delete` |
| **Radarr** | `movies` | `/downloads/Movies` | `+Delete` |
| **Lidarr / Aurral** | `music` / `aurral` | `/downloads/Music` | `+Delete` |
| **Readarr / Books** | `books` | `/data/downloads/Books` | `+Delete` |
| **Audiobooks** | `audiobooks` | `/data/downloads/Audiobooks` | `Default` |
| **Default / Manual** | `Default` | `/downloads` | `+Delete` |

---

## Automated Cleanup & Retention Rules
To prevent `_FAILED_` folders and unpacked media from filling up `/dir/fast-pool/downloads`, lifecycle cleanup is delegated entirely to the *arr apps via API:

### 1. SABnzbd (`Config → Switches`)
- **History Retention:** Set to **`Keep all jobs`**.
  > *Why:* If SABnzbd automatically deletes completed/failed jobs from its history, Sonarr and Radarr lose track of the job before importing or cleaning up the files (and trigger a Health warning).
- **Ignore Samples:** Enabled (`ON`).
- **Cleanup List:** `nzb, sfv, srr, nzb.gz, _*, ds_store, thumbs.db`
- **Category Processing:** Set to **`+Delete`** so leftover `.rar`, `.par2`, and `.nfo` files are purged immediately after unpacking.

### 2. Sonarr & Radarr (`Settings → Download Clients → SABnzbd`)
- **Category:** Must match SABnzbd exactly (`shows` in Sonarr, `movies` in Radarr).
- **Completed Download Handling → Remove Completed:** Enabled (`ON`). Deletes the unpacked folder from `/downloads` once the file is imported to `/data`.
- **Failed Download Handling → Remove Failed:** Enabled (`ON`). Blacklists bad releases, triggers a replacement search, and instructs SABnzbd to delete `_FAILED_` directories from disk.

---

## Maintenance & Troubleshooting Runbook

### Audit NVMe Download Usage
```bash
du -h --max-depth=2 /dir/fast-pool/downloads | sort -hr
```

### Check for ZFS Snapshots Holding Deleted Space
Because `/dir/fast-pool/downloads` is a high-churn scratch dataset, ZFS snapshots will retain deleted files until expired or destroyed:
```bash
zfs list -t all | grep nvme/downloads
```

### Emergency Manual Cleanup (Orphaned Files)
*Only run if Sonarr/Radarr queues are empty and items are confirmed imported or failed:*
```bash
# Remove any leftover failed folders
find /dir/fast-pool/downloads -maxdepth 2 -type d -name "_FAILED_*" -exec rm -rf {} +

# Clear orphaned TV/Movie subfolders (preserves parent category folders)
rm -rf /dir/fast-pool/downloads/Shows/* /dir/fast-pool/downloads/Movies/*
```