# Privacy Policy — BulkyURLs

**Last updated: 2026-12-26**

This policy covers the BulkyURLs Chrome extension, version 0.7.1.

## Summary

BulkyURLs works with links, open tabs and lists on your own device. It has no server, no account, no analytics and no ads. Nothing you do in the extension is sent to the developer, and your data is never sold.

## What BulkyURLs reads

BulkyURLs reads the following to do what you ask of it:

- **Links on web pages.** When you drag a selection box, or choose "Copy visible page links to BulkyURLs" or "Add link to BulkyURLs" from the right-click menu, it reads the address and text of those links.
- **The address of each page you visit.** It is compared on your device with your blocked-sites list, to decide whether drag-select should be on. BulkyURLs does not keep a browsing history.
- **Mouse and key presses on web pages.** These are used only to notice your drag-select shortcut (Shift + left-drag by default). Only the most recent key is held in memory, until it is released. Key presses are never saved or sent. This is off on sites you block.
- **Open tabs.** When you use the Tabs section or "Pull from open tabs", it reads the title, address and icon of your open tabs.
- **Files you choose.** When you import a CSV, it reads the file you pick and takes the URLs from it.

## What is stored on your device

BulkyURLs saves these items with Chrome's `chrome.storage.local`:

| Stored item | What it contains |
|---|---|
| Saved lists | The name you give each list and the full text of the list, including any lines that aren't URLs |
| Drag-select settings | Mouse button, held key, what to do with selected links, box colour, smart select and blocked sites |
| Opening settings | Batch size, delay, limit and the other options for opening URLs |
| Panel layout | Which sections of the panel you left open or closed |
| Selection count | How many links you last selected, for the number on the toolbar icon |
| Settings version | An internal number used to keep the settings format up to date |

This data is not synced to your Google account by the extension.

Some data is held only in memory and is not saved:

- The URL list in the side panel and its undo history, until you close the panel. To keep a list, you have to save or export it.
- The links you last selected on a page, until you make a new selection, click **Clear** while on that page, or leave the page.

"Copy" puts links on your clipboard, and "Export CSV" writes a file where you choose. Both happen only when you click them.

## When other sites are contacted

BulkyURLs sends nothing to the developer, but these features make your browser contact other sites:

- **Opening URLs.** Each site you open receives a normal visit from your browser, just as if you had clicked the link.
- **Open non-URL lines as searches.** This is off by default. If you turn it on, lines that aren't URLs are sent to Google as searches when you open the list. [Google's privacy policy](https://policies.google.com/privacy) applies to those searches.
- **Tab icons.** The Tabs section shows each site's icon. Chrome may request the icon from the address that site provides.

## Deleting your data

- Delete a saved list with the **×** next to its name.
- Remove blocked sites by editing the list under **Settings → Drag-select**.
- Remove the extension from Chrome to delete everything it has stored. CSV files you exported stay where you saved them.

## Permissions

| Permission | Why it's needed |
|---|---|
| `activeTab` | Access the current tab when you use the extension. The permissions below also cover this access |
| `tabs` | List your open tabs with their titles and addresses, and work with the tabs BulkyURLs opens |
| `storage` | Save your lists and settings on your device |
| `contextMenus` | Add "Add link to BulkyURLs" and "Copy visible page links to BulkyURLs" to the right-click menu |
| `sidePanel` | Show BulkyURLs in Chrome's side panel when you click the toolbar icon |
| `http://*/*`, `https://*/*` | Run drag-select and link collection on the web pages you visit |

The page script can also run on local files (`file://`), but only if you turn on "Allow access to file URLs" for BulkyURLs in Chrome's extension settings.

## Limited Use

BulkyURLs' use of user data complies with the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq/), including the Limited Use requirements. Data is used only to provide the features described here. It is not transferred to anyone except as described under "When other sites are contacted", is not used for advertising or to determine creditworthiness, and is not read by the developer or anyone else on the developer's behalf.

## Changes

If the way BulkyURLs handles data changes, this policy and the date at the top will be updated. Past versions are in the [file history](https://github.com/realryanchoi/bulkyurls/commits/main/PRIVACY.md).

## Contact

Questions? Open an issue at https://github.com/realryanchoi/bulkyurls/issues. Issues are public, so please don't include private links.
