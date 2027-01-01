# Storage Paths, GPU & Core Setup

# Storage Paths, GPU & Core Setup

Jellyfin is deployed as part of the **`plex_brainz`** Docker Compose stack on `truenas-vm` and managed via the [Arcane Portal](https://<service>.example.com/) (Projects - Plex_brainz), sharing the same media libraries, Docker networks (`plex_net`, `npm`), and NVIDIA GPU as Plex.

## Host Storage Paths
* **Config & Metadata:** `SEE Docker compose for local storage paths` (NVMe storage for fast SQLite database performance).
* **Transcode Cache:** `${JELLYFIN_TRANSCODE_DIR}` (kept separate from Plex's transcode folder to avoid cleanup collisions).
* **Media Library:** `${HGST_PLEX_MEDIA_PATH}` mounted to `/data` (shared with Plex and the `*arr` stack).

## Deployment Notes
* **Image:** Uses `lscr.io/linuxserver/jellyfin:latest` with standard `PUID`/`PGID` environment variables. *(Note: On fresh deployments or migrations, ensure no stray `.jellyfin-data` marker files exist in the root `/config` directory prior to startup).*
* **Networks:** Attached to `plex_net` (internal stack communication) and `npm` (reverse proxy routing).

## Hardware Transcoding (NVIDIA NVENC)
1. Navigate to **Dashboard > Playback > Transcoding**.
2. Set **Hardware acceleration** to **NVIDIA NVENC**.
3. Enable hardware decoding for supported codecs and check **Hardware encoding**.