# Preferences and Settings

Use **Preferences** for appearance and launch behavior. Use **Settings** for game paths, storage folders, and Curator updates. Changes save immediately, although launch-related changes take effect the next time Curator starts Darktide.

## Appearance

- **Theme** offers **System**, **Dark**, and **Light**. System follows the desktop theme. In Steam Deck Gaming Mode, System uses Dark because Gaming Mode does not report a desktop theme.
- **Font scale** changes the entire interface from 80% to 150% in 5% steps.
- **Language** changes the interface language. English is currently the only available language.

## Launch Preferences

**Show console on launch** displays the Mod Relay console during a modded launch on Windows. It is off by default. On Linux, the setting is shown as enabled but cannot be changed because the console remains visible under Proton.

By default, Curator creates a `mods` link in the Darktide game folder so mods can use game-relative paths. **Load mods from Curator's profile directory (experimental)** uses Curator's profile folder instead. Curator stops using the game-folder link and removes it when Curator owns it and removal succeeds. Some mods expect to run relative to the Darktide folder and may not work in this mode. This preference applies on the next launch.

See [Launching Darktide](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Launching-Darktide) for the default game-folder setup.

## Game Discovery

Settings shows the paths Curator needs to launch Darktide: **Steam install** and **Darktide binary** on Windows, plus **Wine prefix (compatdata)** and **Proton binary** on Linux.

- Automatic discovery is the default. Curator refreshes the paths when it starts, and the fields remain read-only.
- **Override automatic discovery** makes the fields editable and validates what you enter.
- **Discover** runs a fresh automatic search without changing the selected mode.

On Linux, Curator follows the compatibility tool selected for Darktide in Steam. After changing that selection, run **Discover** or restart Curator.

In Steam Deck Gaming Mode, browse and open-folder buttons are disabled because they require Desktop Mode. You can still enter discovery paths manually.

## Storage and Curator Updates

**Open Data Folder** opens the folder containing the mod library, profiles, logs, configuration, and saved application state. **Open Profiles Folder** opens the profiles folder directly. See [Uninstalling and User Data](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Uninstalling-and-User-Data) for the complete layout.

The Updates section shows the **Current version** and includes **Check for Updates** and **Check for Curator updates on startup**. When an update is available, **Download and Restart** installs it. These controls work with the Windows installer and Linux AppImage builds. See [Updates](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Updates) for details.
