# Managing Mods

The **Mods** page shows the active profile's mod list. Each entry shows its source, an **Enabled** checkbox, and the controls available for that mod. Clear **Enabled** to keep a mod in the profile without loading it on the next launch.

Downloads appear in the same list. An update replaces the existing mod entry with its progress, while a new mod appears below the list until the download finishes. Failed downloads can be retried or dismissed.

## Search and View Mods

Use **Search mods** to filter the list by name. **Hide disabled mods** removes disabled entries from view, and **Show only mods with updates** shows only mods with an available update. These filters can be used together.

The Compact and Detailed view buttons change how much information each mod displays. Detailed view includes the thumbnail, summary, and Nexus information and is the default. Curator remembers your choice.

## Change Load Order

Darktide loads mods from top to bottom. Drag the grip at the left edge of a mod to move it, or use **Move up** and **Move down**. A tap on the grip does nothing, which helps prevent accidental moves while scrolling by touch.

Use the lock button to keep a mod at its current position. Other mods move around a locked entry, and that entry cannot be dragged or moved with the buttons. Locks belong to the profile, so another profile can use a different order.

## Versions and Updates

Nexus mods use one of two version choices:

- **Latest** follows new releases and can be marked for an update.
- **Pinned** stays on the version selected in the mod's version list and is not marked for updates.

Untracked and linked mods do not have this setting. Curator shows the source as `Nexus #123`, **Untracked**, or **External**. A Nexus mod set to Latest also shows an update button. Premium members can install from Curator; regular members are taken to the mod's Nexus files page. See [Updates](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Updates) for the full update process.

## Edit or Remove Mods

**Edit details.** Select the pencil button, then use **Edit import details** to correct a mod's name, Nexus association, or recorded version.

- Mods downloaded by Curator cannot be edited because their details come from Nexus.
- Linked mods cannot be edited.
- Only an Untracked mod can be renamed. Nexus supplies the displayed name for a Nexus mod.
- Changing the Nexus identity of a mod with more than one stored version requires confirmation because Curator must remove the older versions.

If Curator refuses a change or cannot save it, the reason appears below the settings so you can correct it and try again.

**Remove from this profile.** Select the remove button and confirm. Other profiles are not affected. If no profile references the mod afterward, Curator removes its files from the shared library the next time it starts. Keep the mod in at least one profile if you want Curator to retain those files.

## Linked Folders

A linked mod uses files stored outside Curator's library. **External** opens that folder in your file manager. If the folder is moved, renamed, or unavailable, the mod instead shows **Folder unavailable**. Restore the folder, or remove the mod from the profile and link its new location.

Curator does not write to or delete a linked folder.

## AML and Other Mod Managers

[AML](https://www.nexusmods.com/warhammer40kdarktide/mods/246) and similar mods manage load order inside the game. Add AML to a profile and enable it like any other mod. Curator shows a warning when an enabled alternate manager is controlling the order.

Curator still lets you drag, move, and lock entries while AML is active. Those changes are saved, but they do not affect the in-game order. Locks also have no effect on the order used by AML. Configure the load order through AML while it is enabled.

The **Enabled** checkboxes still determine which mods Curator prepares for the profile. Curator also continues to manage profiles, downloads, and updates.

When no alternate manager is enabled, Curator resumes using its saved load order on the next launch.
