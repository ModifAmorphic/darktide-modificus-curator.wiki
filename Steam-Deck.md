# Steam Deck

Modificus Curator runs as a native Linux application on Steam Deck. Complete the initial setup in Desktop Mode, then use Curator from Gaming Mode. Do not force Proton on the Curator shortcut.

Curator uses Mod Relay and Darktide's Proton setup for modded launches. Starting Darktide from its normal Steam entry remains the vanilla path.

## Setup in Desktop Mode

Open Konsole and install the AppImage:

```sh
curl https://raw.githubusercontent.com/ModifAmorphic/darktide-modificus-curator/main/scripts/install.sh | sh
```

The installer creates a desktop entry and keeps the AppImage at:

```text
~/.local/share/Modificus Curator/appimage/Modificus.Curator.AppImage
```

It also creates the `modificus-curator` command. The installation uses your user account and does not require root. See [Installation](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Installation) for alternatives.

Add Curator to Steam so it appears in Gaming Mode:

1. Open Steam in Desktop Mode.
2. Choose **Add a non-Steam game**.
3. Select **Modificus Curator**. If it is not listed, use **Browse** and select the AppImage at the path above.

Curator is a native Linux application, so do not select a compatibility tool for its Steam shortcut. Curator reads the Proton choice assigned to Darktide and uses it when launching the game. If no tool was chosen manually, Curator follows Steam's recorded recommendation for Darktide.

The AppImage path stays the same after Curator updates, so the Steam shortcut continues to work.

Launch Curator in Desktop Mode to create profiles, sign in to Nexus, enable download links, and add mods. See [Getting Started](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Getting-Started) for the setup sequence.

## Touch Scrolling

Enable Steam Input's native touchscreen support for Curator:

1. Open Curator's Steam library page and its controller configuration.
2. Choose **Edit Layout**.
3. Open **Action Sets**.
4. Open the settings for **Default** or **In-Game Controls**.
5. Add an **Always-On Command**, then select **System > Touchscreen Native Support**.

You can then drag across Curator's lists to scroll. On the mod list, the grip at the left edge is reserved for reordering. A locked mod ignores drags on the grip. See [Managing Mods](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Managing-Mods) for load-order controls.

## Play in Gaming Mode

1. Start **Modificus Curator** from the Steam library.
2. Select the profile you want.
3. Enable, disable, reorder, or change version choices as needed.
4. Press **LAUNCH DARKTIDE**.

Starting Darktide from its own Steam entry remains vanilla. Select a different active profile in Curator before launching when you want another mod setup.

Controller navigation with the D-pad or sticks is not yet supported ([#178](https://github.com/ModifAmorphic/darktide-modificus-curator/issues/178)). Use the touchscreen or a Steam Input mouse or trackpad mapping. To type, select the field and press **Steam + X** to open the keyboard ([#179](https://github.com/ModifAmorphic/darktide-modificus-curator/issues/179)).

You can manage the active mod list and launch from Gaming Mode. Premium members can also install available updates and DMF without leaving Curator. When **Theme** is set to System, Curator uses Dark in Gaming Mode; explicit Light and Dark choices remain unchanged.

## Tasks That Require Desktop Mode

Gaming Mode does not support Curator's file pickers, folder buttons, or Nexus browser workflows. Return to Desktop Mode to:

- import archives or folders;
- link an external folder or open one in the file manager;
- add new mods from the Nexus website;
- install updates through the Nexus website with a regular account;
- sign in to Nexus.

The **Add** button is disabled in Gaming Mode. Curator explains the Desktop Mode requirement on affected controls.
