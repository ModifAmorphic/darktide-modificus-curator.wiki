# Nexus Integration

The **Nexus** page controls sign-in, Nexus download links, and mod update settings. Nexus is optional; profiles, local imports, and modded launching work without an account.

## Sign In or Out

Press **Sign in to Nexus** and approve Curator in the browser. The Nexus page then shows the signed-in account and whether Premium access was confirmed.

If Curator says it could not verify the account, the sign-in completed but the account check failed. Check the connection and try again.

Use **Clear Nexus sign-in** to sign out. This does not remove downloaded mods or change any profile. Use this control before leaving a shared PC. On Steam Deck, complete sign-in from Desktop Mode because it requires a browser.

## Regular and Premium Accounts

A signed-in regular account can:

- check Nexus mods for updates;
- send Nexus **Mod manager download** links to Curator;
- open a mod's Nexus files page when an update is available.

A verified Premium account can also:

- install available updates and DMF directly in Curator;
- enable **Install updates automatically (Premium)**;
- find and download mods during a mod-list import when they are not already in the profile, library, or a folder next to the list.

See [Importing a Mod List](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Importing-a-Mod-List) for the import process.

## Nexus Download Links

Nexus uses `nxm://` links for **Mod manager download**. Only one installed mod manager should handle those links at a time.

- **Enable Darktide download links** asks for confirmation because it may replace Vortex, Mod Organizer 2, Nexus Mod Manager, or another program as the current handler.
- **Disable Darktide download links** removes Curator's registration only. It does not remove another program's registration.

If you switch mod managers, disable the links in the current manager and enable them in the one you want to use.

## Update Settings

The **Update checks** section includes:

- **Check for updates automatically**, which controls periodic checks;
- **Interval (minutes)**, which defaults to 10;
- **Install updates automatically (Premium)**, which installs available updates after a successful check.

See [Updates](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Updates) for manual checks, rate limits, and installation behavior.
