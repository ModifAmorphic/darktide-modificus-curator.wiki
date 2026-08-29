# Launching Darktide

Use **LAUNCH DARKTIDE** in Curator to start a modded game with the active profile. Starting Darktide directly from Steam remains the vanilla, unmodified path.

## Launch Requirements

A profile must be active, Darktide must not already be running, and another launch cannot already be in progress. Curator disables the launch button when one of these conditions is not met.

Curator normally finds Steam, Darktide, and the required Proton paths automatically. If a path is missing, **LAUNCH DARKTIDE** opens **Configure discovery paths** instead. Enter the missing paths, press **Submit**, and try again. See [Getting Started](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Getting-Started) for initial setup or [Preferences and Settings](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Preferences-and-Settings) to change discovery settings.

## Starting a Modded Game

When you press **LAUNCH DARKTIDE**, Curator:

1. Prepares the active profile's enabled mods and writes their load order.
2. Creates or refreshes a `mods` link in the Darktide game folder. The link points to the prepared profile and allows mods to use paths relative to the game folder. Curator never claims a `mods` entry that it does not own.
3. Starts Darktide through [Mod Relay](https://github.com/ModifAmorphic/darktide-mod-relay), which loads the profile's mods. Curator does not patch, replace, or copy Darktide files.

The **Launching Darktide** screen remains visible while Curator prepares the profile and Relay starts the game. It has no cancel button. If preparation fails, Curator shows the error and then returns control to the main window.

If AML or another compatible mod manager is enabled, Curator still prepares the profile but lets that mod control the in-game load order. See [AML and Other Mod Managers](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Managing-Mods#aml-and-other-mod-managers) for details.

While Darktide is running, Curator blocks profile switching and profile creation, cloning, or deletion. You can still edit the active profile and its mod list. A mod-list change makes the status at the bottom of the window show **Darktide: running (changes pending)**. Curator uses the changes the next time it launches the game.

## Launch Problems

**Launch failed** reports a general launch error. **Couldn't prepare mods for launch** means Curator could not prepare the active profile, and the message includes the underlying reason, such as a missing or locked folder.

See [Troubleshooting](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Troubleshooting) for common fixes. Curator's log covers profile preparation and startup; Relay's log covers the modded launch itself.

### Game Folder Conflicts

If the Darktide game folder already contains a `mods` entry that Curator did not create, Curator stops before changing it. This can happen when a previous modding setup created a real `mods` folder or another link.

- **Rename** moves the existing entry aside using a name such as `mods_YYYYMMDD-HHMM`, adds a small README explaining what happened when possible, and retries the launch once.
- **Cancel** stops the launch and leaves the existing entry untouched.

Curator does not delete the existing entry. If an older modding method also patched Darktide files, remove that patch or use Steam's file verification before launching through Curator.
