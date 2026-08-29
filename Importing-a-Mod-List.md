# Importing a Mod List

Curator can read an existing load-order file, such as Darktide Mod Loader's `mod_load_order.txt` or a list exported by another tool. It compares the folder names in the file with the active profile and Curator's mod library.

Open the **Add** menu on the Mods page, choose **Import mod list**, and select the file. Each line should contain one mod folder name. Curator ignores blank lines and lines that begin with `--`.

## Import Options

Curator shows how many entries it found and how many already belong to the active profile. It does not contact Nexus until you choose an import option.

**Reorder mods** changes the order of matching mods already in the profile. It does not add or download anything, and it does not contact Nexus. Entries found only in Curator's library, and entries Curator cannot find, are shown as skipped. Mods omitted from the file keep their existing order after the listed matches, and locked positions remain fixed.

**Reorder and import mods** can also add mods from Curator's library, import mod folders stored next to the list file, and find missing mods on Nexus. Premium members can download missing Nexus mods without leaving Curator.

## Finding Mods to Add

Curator first checks its mod library and the folder containing the list. A local mod folder must contain a matching mod file, for example `my_mod/my_mod.mod`. When Curator finds one, it can import the folder and add the mod to the profile.

For unidentified entries, Curator searches Nexus one at a time and displays possible matches with the mod title and Nexus ID. Choose **Accept** to use a match. A single result whose name clearly matches the folder name is accepted automatically.

You can search again by entering a Nexus mod ID, URL, or name in **ID, URL, or mod name**, then pressing **Find** or Enter. Choose **Change** if you want to replace an accepted match.

Curator can associate a nearby local folder with Nexus without Premium. Finding and downloading a mod that exists only on Nexus requires a signed-in Premium account. Without Premium, those entries remain visible and are marked as skipped.

If an automatic search fails or Nexus limits that request, the entry remains unidentified and Curator continues with the next one. The search never applies changes. Choose **Stop search** to cancel the remaining searches while keeping matches already found.

For a local folder associated with Nexus, you may enter its installed version or leave the version blank. A blank version is shown as unknown until a later update records it. A mod downloaded from Nexus gets its version from the download.

## Review and Apply

The list shows what Curator will do with each entry. Matches already in the profile cannot be skipped. Library additions, local imports, and downloads are included by default; use **Skip** to leave one out and **Undo** to include it again.

**Apply** becomes available after the search has finished or been stopped, any manual Nexus check has completed, and at least one entry can be changed. Curator then:

1. Imports the selected local folders and adds selected library mods to the profile.
2. Reorders matched and newly added mods to follow the file while keeping locked positions fixed.
3. For Premium members, queues downloads for accepted Nexus mods that are not yet in Curator.

Curator confirms Premium access before making any changes that include downloads. If it cannot confirm the account, it shows an error and leaves the profile unchanged. As downloads finish, Curator places the new mods in the order specified by the file.

A failure while Curator imports a folder or finds a download remains visible so you can correct it and choose **Apply** again. Repeating Apply reuses existing imports and profile memberships, and it does not create a second active download for the same mod. Entries Curator still cannot identify are left unchanged and can be added manually later.

If Nexus limits Curator while it is locating files for Premium downloads, Curator stops adding more downloads. Downloads it already found are still queued and continue normally. The error remains visible, and you can choose **Apply** later to finish the remaining entries.

Choose **Back** to return to the import options or **Cancel** to close the import without changes. These controls are unavailable while Apply is running.
