# Troubleshooting

Start with the section that matches the problem. Curator and Relay logs are listed at the bottom of this page.

## Game Discovery and Launching

**Game not detected**

- Open **Settings**, find **Discovery**, and press **Discover**.
- If automatic discovery still misses a path, enable **Override automatic discovery** and enter **Steam install** and **Darktide binary**. On Linux, also enter **Wine prefix (compatdata)** and **Proton binary**. Darktide's compatdata folder is usually under `steamapps/compatdata/1361210`.
- If **LAUNCH DARKTIDE** opens **Configure discovery paths**, fill in the missing values, press **Submit**, and try again.

On Linux, Curator follows the Proton tool selected for Darktide in Steam. Run **Discover** again after changing that selection.

**Launch failure**

- **Couldn't prepare mods for launch** includes the reason Curator could not prepare the profile, such as a missing or locked folder.
- **LAUNCH DARKTIDE** remains disabled while Darktide is already running.
- Disable or remove a suspected broken mod, then try another launch.
- Check both the Curator and Relay logs. Relay's log covers the modded game startup.

**Existing mods folder**

Curator found a `mods` entry in the Darktide game folder that it does not own. **Rename** moves it aside and retries once; **Cancel** stops without changing it. Curator does not delete the existing entry. If an older modding method patched Darktide files, remove that patch or use Steam's file verification first.

## Nexus and Downloads

**Nexus sign-in**

Make sure the browser can open and the computer is online. If Curator reports that the account could not be verified, the sign-in completed but the account check failed. Retry when the connection is available. On Steam Deck, sign in from Desktop Mode.

**Wrong download handler**

If **Mod manager download** opens another program, that program owns the `nxm://` link type. On Curator's **Nexus** page, press **Enable Darktide download links**. To return links to another manager, press **Disable Darktide download links**, then register them in the other program.

**Download failure**

- Use **Retry** on a failed download.
- Confirm that Curator is still signed in and the target profile still exists.
- Confirm that a profile is active before selecting a Nexus manager-download link.
- Curator accepts links for Darktide only and names the other game when it rejects a link.

**Rate limit**

When Nexus limits update checks, Curator shows **Refresh disabled due to rate-limiting**. The tooltip shows when the refresh button will become available. Curator also delays repeated manual checks after ten checks within an hour; that wait time appears in the same tooltip.

## Mods and Imports

**Mod folder conflict**

Two mods with the same inner folder name cannot coexist in one profile. Keep them in separate profiles or import only the one you want.

**Missing linked folder**

The external folder was moved, renamed, or is on an unavailable drive. Restore it, then refresh the Mods page. Otherwise, remove the mod from the profile and link its new location. Curator does not modify linked folders.

## Steam Deck

- If dragging selects text instead of scrolling, add **Touchscreen Native Support** to the active Steam Input action set. See [Steam Deck](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Steam-Deck).
- Press **Steam + X** when a text field does not open the keyboard.
- Remove any forced compatibility tool from the Curator shortcut. Curator is a native Linux application.
- Return to Desktop Mode when a file, browser, or folder control says it requires Desktop Mode.

## Curator Updates

In-app updates are available only in the Windows installer and Linux AppImage builds. Open **Settings** and press **Check for Updates** to check manually.

The Windows portable ZIP and Linux standalone tarball must be updated manually. Download the new version from the [releases page](https://github.com/ModifAmorphic/darktide-modificus-curator/releases) or run the standalone installer again. See [Updates](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Updates) for more information.

## Logs and Bug Reports

- Windows: `%LOCALAPPDATA%\ModifAmorphic\Modificus Curator\logs`
- Linux: `~/.local/share/Modificus Curator/logs`

Curator creates `curator-YYYYMMDD.log` for the application and `relay-YYYYMMDD.log` for modded launches. When [opening an issue](https://github.com/ModifAmorphic/darktide-modificus-curator/issues), include the relevant logs, Curator version, operating system, and steps that reproduce the problem. Do not include access tokens, API keys, or other secrets.
