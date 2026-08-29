# Updates

Mod updates come from Nexus Mods. Curator application updates are handled separately and depend on how Curator was installed.

## Check for Mod Updates

Curator checks the active profile's Nexus mods:

- when Curator starts with a profile active or you switch profiles, unless a recent check already ran;
- on a timer while Curator is open, every 10 minutes by default;
- when you press **Check for updates now** on the Mods page.

The automatic timer and its interval are configured on the [Nexus Integration](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Nexus-Integration) page. Curator remembers available updates for each profile, including after a restart.

After ten manual checks within an hour, Curator limits further manual checks to one every two minutes. The button's tooltip shows when you can check again. If Nexus applies its own rate limit, the Mods page shows **Refresh disabled due to rate-limiting** and keeps the button disabled until the reset time shown in its tooltip.

## Install Mod Updates

A Nexus mod set to **Latest** shows a highlighted update button when an update is available or its installed version is unknown.

- **Premium:** the update downloads and installs in Curator. The mod entry displays the download progress and returns to normal when installation finishes.
- **Regular account:** the button opens the mod's Nexus files page. Use **Mod manager download** there, or download the archive and import it manually.
- **Version unknown:** the update button remains available so you can install or locate a current version. A Premium installation records that version automatically.

Mods set to **Pinned** are not marked for updates because they are meant to stay on the selected version. See [Managing Mods](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Managing-Mods) for Latest and Pinned settings.

With **Install updates automatically (Premium)** enabled, Curator queues available updates after each successful check. Mods with an unknown installed version are excluded and must be updated manually. If Curator cannot find a download file for one mod, it reports that mod after checking the rest. Download failures remain visible in the mod list with retry controls.

## Update Curator

The Windows installer and Linux AppImage builds can update Curator from inside the application.

- **Check for Curator updates on startup** controls the automatic startup check.
- When an update is available, a notice appears at the bottom of the window. Open it and confirm to download the update. Curator shows the progress and restarts when the update is ready.
- In **Settings**, use **Check for Updates** to check manually. **Download and Restart** appears there after an update is found.

The Windows portable ZIP and Linux standalone tarball do not update themselves. Download the new version from the [releases page](https://github.com/ModifAmorphic/darktide-modificus-curator/releases), or run the standalone Linux installer again. Profiles, mods, and settings are stored separately and remain in place. See [Uninstalling and User Data](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Uninstalling-and-User-Data) for their locations.
