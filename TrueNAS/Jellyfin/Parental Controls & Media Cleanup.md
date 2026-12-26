# Parental Controls & Media Cleanup

### 1. Kids' Age Limits (Parental Ratings)
Because `k0lin/jellyfin-plugin-sso` maps Authentik groups to library folders rather than numeric age ratings, parental limits are set once per user profile in Jellyfin (and automatically respected by Moonfin on TVs):

1. Have the child sign in once via Authentik (or Quick Connect) so Jellyfin generates their user profile.
2. Open **Dashboard > Users > [Child's Profile] > Parental Control**.
3. Set **Maximum allowed parental rating** (e.g., `PG` / `TV-PG`).
4. Check **Block items with no or unrecognized rating** for both **Movies** and **Shows** so unrated files cannot bypass the filter.
5. *(Optional)* Configure an **Access Schedule** to restrict viewing hours, then click **Save**.

### 2. Ghost Shows & Empty Folder Cleanup (Sonarr / Radarr / Jellyfin)
* **Why Empty Shows Show as "Watched":** Jellyfin marks any series folder containing `0` detected video episodes with a green **Watched** checkmark.
* **Sonarr/Radarr Behavior:** Enabling **Settings > Media Management > Show Advanced > Delete Empty Folders** in Sonarr/Radarr only removes empty *season* subfolders—it never deletes a tracked show's root folder or folders for shows already removed from Sonarr/Radarr.
* **Proper Removal Workflow:**
  1. Delete unwanted shows/movies directly inside **Sonarr** or **Radarr** with **"Delete all files"** checked.
  2. Sweep any leftover empty root folders on TrueNAS/Linux before scanning:
     ```bash
     # Preview empty folders safely first
     find /mnt/HGST_Pool/PlexMedia/Shows -maxdepth 2 -type d -empty

     # Delete empty folders
     find /mnt/HGST_Pool/PlexMedia/Shows -maxdepth 2 -type d -empty -delete
     ```
  3. Run **Dashboard > Libraries > Scan Library** in Jellyfin to clear removed entries from Jellyfin and Moonfin.