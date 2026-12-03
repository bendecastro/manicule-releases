# Back up and import

Back to the [guide](README.md).

## Back up your library
<!-- guide: commands state.preview state.replace state.add state.sideFiles -->

Your bookmarks themselves live in the browser. Between your computers, the library carries them (see [Share your library](settings.md#share-your-library-with-your-other-browsers)); a browser not connected to a library keeps its own. Manicule's extras (tags, notes, favorites, due dates, the reading queue, Trash, smart collections, kept page text and your settings) live in Manicule. A backup file holds all of these, so you can bring them back on this computer or move them to another.

**Keys**: none; backups are in Settings.

**Mouse**: open Settings, **Backup**.

- **Export** saves one file named `manicule-everything` and the date. Keep it somewhere safe.
- **Bookmarks only (HTML)** saves your bookmarks, with tags and notes, as a file other browsers and bookmark services can import.
- **Import** reads a Manicule file back. It first shows what would change, then offers two choices:
  - **Add to what is here**: adds what this browser lacks. For a page in both, the version changed more recently wins. Undo takes the pages back.
  - **Replace everything**: this browser's Manicule data becomes the file's. If there is data here, Manicule first offers to save a copy of it.
- With the helper set up, **Scheduled backup** saves a backup file every day or every week on its own, and keeps the last 14 copies.

**Example**: before reinstalling your computer, click **Export**. Afterwards, install Manicule, sign in to the browser so your bookmarks come back, then **Import** the file and choose **Add to what is here**.

A backup file does not hold the bookmarks themselves, your permissions or your shortcuts.

## Bring bookmarks from another app
<!-- guide: commands import.preview import.apply import.undo -->

Import can also read bookmarks from other browsers and bookmark services. It recognises the file by what is in it. Everything goes into a new **Imported** folder in Other bookmarks, and one Undo takes all of it back.

You can import:

- a bookmarks file (HTML) from Chrome, Firefox, Raindrop, linkding or similar;
- a Raindrop CSV export: its collections become folders, and its tags, notes, pictures and favorites come too;
- a Karakeep or Linkwarden export: lists and collections become folders;
- a Pocket export: every saved page with its tags and the date it was saved.

An old Manicule backup zip of Markdown files is refused; export a Manicule file instead. Pages you already have are skipped, and your own tags and notes are never overwritten. Unread and archived pages from linkding, Karakeep and Pocket get the tags `unread` and `archived`. Files over 32 MB are refused.

**Keys**: none; import is in Settings.

**Mouse**: open Settings, **Backup**, click **Import**, and choose the file. Check the preview, then confirm.

**Example**: you are moving from Raindrop. Export a CSV from Raindrop, then in Manicule click **Import** and choose it. The preview says how many bookmarks and folders will be added and which are already here. Confirm, and your Raindrop collections appear under Imported.

If your bookmarks change between the preview and confirming, Manicule changes nothing and asks you to preview again.
