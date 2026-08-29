# Adding Mods

Open **Add** on the Mods page to choose how to add a mod to the active profile:

- **Add Nexus Mods** opens the Darktide section of Nexus Mods.
- **Import mod list** imports an existing load-order file.
- **Add Mod (archive)** imports a ZIP, 7z, RAR, or another supported archive.
- **Add Mod (folder)** imports an extracted mod folder.
- **Link external folder** uses a folder without copying it into Curator's library.

You can also drag an archive or mod folder onto the mod list. On Steam Deck, use Desktop Mode for adding mods because the browser and file pickers are unavailable in Gaming Mode.

## Download from Nexus

To use Nexus **Mod manager download** links:

1. Sign in on Curator's **Nexus** page.
2. Press **Enable Darktide download links**.
3. On a Darktide mod page, select **Vortex** or **Mod manager download**.

Curator starts if needed and displays the download in the mod list. When it finishes, Curator adds the mod to the active profile and stores its Nexus details. An active profile is required.

See [Nexus Integration](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Nexus-Integration) for sign-in, download links, and Premium features.

## Import an Archive or Folder

Choose **Add Mod (archive)** or **Add Mod (folder)**, then select the file or folder. Curator asks you to review:

- **Mod name**, the name shown in Curator;
- **Source**, either **Untracked** or **Nexus Mods**;
- **Mod URL or ID** and a required **Version** when Nexus Mods is selected;
- **Version policy**, either **Latest** or **Pinned to this version**.

Press **Import** after the details are correct. A Nexus source lets Curator check for updates and link to the mod's Nexus page. Use Untracked for mods that do not come from Nexus.

Each Darktide mod contains an inner folder name used by the loader. Two mods with the same inner folder name cannot be active in one profile. If Curator shows **Mod folder conflict**, keep the mods in separate profiles or import only the one you intend to use.

See [Importing a Mod List](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Importing-a-Mod-List) to add or reorder several mods from a text file.

## Link an External Folder

Choose **Link external folder** to use a mod where it already exists. Curator records the path but does not copy or modify the folder.

The folder must remain available. If it is moved, renamed, or on a disconnected drive, the mod shows **Folder unavailable**. Restore the folder or link its new location. Linked mods change only when you change the external files.

## Add Darktide Mod Framework

Most Darktide mods require [Darktide Mod Framework](https://www.nexusmods.com/warhammer40kdarktide/mods/8) (DMF). When a new profile without DMF becomes active, Curator offers to add it the next time you open **Mods**.

If DMF is already in Curator's library, confirming adds it immediately. Otherwise, Premium members can download it in Curator, while regular members are sent to its Nexus page. You can decline the offer and add DMF later through any normal add method.
