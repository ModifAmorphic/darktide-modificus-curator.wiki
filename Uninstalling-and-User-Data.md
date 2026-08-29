# Uninstalling and User Data

A normal uninstall removes Curator while preserving profiles, mods, configuration, and logs. A complete removal also deletes that user data.

## Where Your Data Lives

Curator keeps profiles, the mod library, configuration, and logs in one data root, separate from the program files.

**Windows:**

| What | Location |
| --- | --- |
| Data root (profiles, mod library, logs, config) | `%LOCALAPPDATA%\ModifAmorphic\Modificus Curator` |
| Profiles | `<data root>\profiles` |
| Mod library | `<data root>\mods` |
| Configuration | `<data root>\config.json` |
| Remembered state (active profile, known mod updates, window size) | `<data root>\app-state.json` |
| Logs | `<data root>\logs` (`curator-YYYYMMDD.log`, `relay-YYYYMMDD.log`) |
| Thumbnail cache | `<data root>\cache\mod-thumbnails` |
| Program files (installer build only) | `%LOCALAPPDATA%\ModifAmorphic.ModificusCurator` |

**Linux** (both distributions share this root):

| What | Location |
| --- | --- |
| Data root and install root | `~/.local/share/Modificus Curator` |
| AppImage distribution | `<root>/appimage/Modificus.Curator.AppImage` |
| Standalone distribution | `<root>/app` and `<root>/relay` |
| Profiles / mod library / logs / config / state | `<root>/profiles`, `<root>/mods`, `<root>/logs`, `<root>/config.json`, `<root>/app-state.json` |
| Command link | `~/.local/bin/modificus-curator` |
| Desktop entries | `~/.local/share/applications/modificus-curator.desktop` (plus a Nexus-link handler entry when registered) |
| In-app update state | `/var/tmp/velopack/ModifAmorphic.ModificusCurator` |

Mods you keep outside Curator (linked external folders) are never copied or deleted by Curator; unlinking or uninstalling does not touch them.

## Uninstalling on Windows

1. Close Curator (and Darktide).
2. Open Windows Settings > Apps, find **Modificus Curator**, and uninstall. This removes the program only.

Your data root (`%LOCALAPPDATA%\ModifAmorphic\Modificus Curator`) is separate and preserved. To remove it as well:

**Warning: deleting this folder removes every profile and the entire mod library. Back it up first if you might return.**

1. Open File Explorer.
2. Enter `%LOCALAPPDATA%\ModifAmorphic` in the address bar and press Enter.
3. Delete the **Modificus Curator** folder.

## Uninstalling on Linux

Do not run the Linux uninstallers with `sudo`. They are designed to remove files from your user account only.

**Remove the AppImage.** This removes the AppImage, desktop integration, Curator's Nexus-link handler files, and Curator's update state. It preserves profiles, mods, configuration, logs, and any standalone installation.

```sh
curl https://raw.githubusercontent.com/ModifAmorphic/darktide-modificus-curator/main/scripts/uninstall.sh | sh
```

**Remove the standalone build.** This removes `app/`, `relay/`, its command link, and its Nexus-link desktop entry. It preserves user data, the AppImage, and AppImage update state.

```sh
curl https://raw.githubusercontent.com/ModifAmorphic/darktide-modificus-curator/main/scripts/uninstall-standalone.sh | sh
```

**Remove everything.** Either command below removes both Linux distributions and the entire data root, including all profiles, mods, configuration, logs, and application state.

**Warning: this cannot be undone. Back up the data root before continuing if you may want any profiles or mods later.**

Using the AppImage uninstaller:

```sh
curl https://raw.githubusercontent.com/ModifAmorphic/darktide-modificus-curator/main/scripts/uninstall.sh | sh -s -- --purge-data
```

Using the standalone uninstaller:

```sh
curl https://raw.githubusercontent.com/ModifAmorphic/darktide-modificus-curator/main/scripts/uninstall-standalone.sh | sh -s -- --purge-data
```

The AppImage and standalone build can coexist. They share the same data root and `modificus-curator` command link. The most recently run installer controls that link, while each normal uninstaller removes only its own distribution.

## Game Folder Cleanup

Curator's only footprint in the Darktide game folder is the `mods` link it creates at launch. The uninstallers do not remove it. See [Launching Darktide](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Launching-Darktide) for how Curator uses the link.

After uninstalling, you may delete a Curator-owned `mods` link yourself. The vanilla game does not use it. If `mods` is a real folder or belongs to another tool, leave it in place. Curator never claims an entry it does not own.
