# Client Access (Moonfin & Quick Connect)

Because native clients do not render the custom web login button, Android, Android TV, and Fire TV devices authenticate via **Quick Connect** using the **Moonfin** client.

1. **Server Setting:** Ensure **Enable Quick Connect on this server** is checked under **Dashboard > General**.
2. **Moonfin Sign-In:**
   * Open Moonfin and connect to `https://<service>.example.com` *(Note: After major Moonfin updates, re-enter the server URL if Quick Connect does not immediately appear)*.
   * Select **Quick Connect** to display a 6-character code and QR code.
   * Scan the QR code with a phone already signed into Jellyfin via Authentik, or open **User Profile > Quick Connect** at `https://<service>.example.com/Moonfin/Web/` and enter the code to authorize.
3. **Moonbase Server Plugin & Sync:**
   * **Plugin Repository:** [RadicalMuffinMan Moonbase Plugin](https://github.com/Moonfin-Client/Plugin)
   * **Post-Install / Update Step:** After installing or updating Moonbase and restarting Jellyfin, run **Dashboard > Scheduled Tasks > Moonfin Startup** once to unpack the self-hosted web client (`/Moonfin/Web/`).
   * **Settings & Layout Sync:** Keep **Moonbase Sync** enabled in **Dashboard > Plugins > Moonbase** (and **Settings > Plugin > Plugin Sync** on each TV client) so themes, home screen layouts, and Seerr settings sync across devices.
   * **Push Admin Defaults:** To force updated global/TV defaults out to existing devices, run **Dashboard > Plugins > Moonbase > Actions > Apply Defaults**.