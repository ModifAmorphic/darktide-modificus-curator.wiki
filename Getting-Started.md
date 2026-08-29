# Getting Started

This guide covers the first Curator setup, from finding Darktide to launching an active profile.

## First Run

The first time you start Modificus Curator, **Welcome to Curator** offers two choices:

- **Set up Nexus** opens the Nexus page so you can sign in.
- **Continue without Nexus** closes the welcome screen and leaves Nexus disconnected.

Nexus is optional. Profiles, locally imported mods, and modded launching all work without an account.

Curator also searches for Steam and Darktide when it starts. On Linux, it finds the Proton setup used by Darktide. Most installations need no manual changes.

If a required path is missing, pressing **LAUNCH DARKTIDE** opens **Configure discovery paths**. Enter the missing values, press **Submit**, and try the launch again. You can review these paths at any time in **Settings**. See [Preferences and Settings](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Preferences-and-Settings) for details.

## Create a Profile

A profile is a named mod list with its own load order and launch settings.

1. Open **Profiles** from the left navigation.
2. Press **Add profile**.
3. Enter a name and, optionally, a short description.
4. Press **Save**.

The new profile becomes active immediately. **LAUNCH DARKTIDE** always uses the active profile. See [Profiles](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Profiles) for profile switching, cloning, and launch settings.

## Add Darktide Mod Framework

Most Darktide mods depend on Darktide Mod Framework (DMF). After you create a profile without DMF and open **Mods**, Curator offers to add it.

If DMF is already in Curator's library, confirming adds it to the profile. Otherwise, Premium members can download it in Curator. Regular members are directed to the [DMF page on Nexus](https://www.nexusmods.com/warhammer40kdarktide/mods/8).

You can decline the offer and add DMF later like any other mod.

## Connect Nexus (Optional)

Open **Nexus**, then:

1. Press **Sign in to Nexus** and complete the approval in your browser.
2. Press **Enable Darktide download links** if you want Nexus **Mod manager download** buttons to send mods to Curator.

See [Nexus Integration](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Nexus-Integration) for Premium features and choosing which mod manager receives Nexus links.

## Add Your First Mod

Choose any of these methods:

- On Nexus Mods, select **Vortex** or **Mod manager download**. Curator displays the download in the mod list and adds it to the active profile when it finishes.
- On the Mods page, open **Add** and choose **Add Mod (archive)** or **Add Mod (folder)**. Review the mod name, source, version, and version choice, then press **Import**.
- Drag an archive or mod folder onto the mod list.

The mod belongs to the profile once it appears in the list. Leave **Enabled** selected to load it at launch. See [Adding Mods](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Adding-Mods) for every add method.

## Start a Modded Game

Press **LAUNCH DARKTIDE**. Curator prepares the active profile and starts Darktide through Mod Relay. The game files are not patched. Starting Darktide directly from Steam remains the vanilla path.

See [Launching Darktide](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Launching-Darktide) for launch details and possible conflicts.

Other useful guides:

- [Managing Mods](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Managing-Mods) covers load order, locks, versions, and filters.
- [Updates](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Updates) covers mod and Curator updates.
- [Steam Deck](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Steam-Deck) covers Deck setup and Gaming Mode.
