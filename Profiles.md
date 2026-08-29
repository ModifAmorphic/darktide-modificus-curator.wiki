# Profiles

A profile is a named mod list with its own load order and launch settings. All profiles share Curator's mod library, so a mod only needs to be stored once.

The top of the **Profiles** page shows the active profile. Select it to open the profile list and choose another one. The **Mods** page and **LAUNCH DARKTIDE** always use the active profile.

## Create or Edit a Profile

Press **Add profile** to begin a new profile. Enter a required **Name**, add an optional one-line **Description**, and press **Save**. Nothing is stored until you save.

To change the active profile, edit its name, description, or settings and press **Save**. **Cancel** reloads the last saved version.

Curator disables **Add**, **Clone**, and **Delete** while a new profile is being created. If you try to leave with unsaved changes, **Save changes?** offers three choices:

- **Save** stores the changes and continues.
- **Don't save** discards the changes and continues.
- **Cancel** keeps the current page and edits open.

## Profile Settings

Each profile has its own launch settings:

- **Environment variables** pass name and value pairs to the game.
- **Game arguments** add command-line arguments for Darktide.
- **Write Lua mod logs to the log file** records Lua mod output in the Relay log.
- **Skip splash screens and intro video** skips Darktide's opening sequence.

These settings take effect on the next launch.

## Clone or Delete a Profile

**Clone profile** copies the description, mods, enabled states, load order, locks, version choices, and launch settings. The copy receives a name such as `My Profile (Copy 1)` and becomes active immediately.

Cloning does not change the original profile or duplicate mod files. It is useful when you want to test changes without altering a working setup.

**Delete profile** removes that profile and its prepared launch files after confirmation. It does not remove mods still used by another profile. If no profile references a mod, Curator removes that mod from the shared library the next time it starts.

## Changes During a Running Game

Curator prevents profile switching, creation, cloning, and deletion while Darktide is running. You can still edit the active profile and its mod list.

After a mod-list change, the status at the bottom of the window shows **Darktide: running (changes pending)**. Profile and mod-list changes take effect on the next modded launch.
