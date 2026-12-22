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

**Mouse**: open Settings, **Backup**, click **Import**, and choose the file. Check the preview, then confirm. The preview's **Fill in covers and descriptions** box is ticked: confirming then asks the browser for access to all sites and, once the bookmarks are in, [fills them in](#fill-in-your-library). Say no, or untick the box, and the bookmarks are imported as they are.

**Example**: you are moving from Raindrop. Export a CSV from Raindrop, then in Manicule click **Import** and choose it. The preview says how many bookmarks and folders will be added and which are already here. Confirm, and your Raindrop collections appear under Imported.

If your bookmarks change between the preview and confirming, Manicule changes nothing and asks you to preview again.

## Fill in your library
<!-- guide: commands goTo.missingDetails fillIn.start fillIn.cancel fetchPage.start fetchPage.progress fetchPage.cancel; places Missing details -->

Bookmarks you made before Manicule, or brought in from another app, often have no picture or description. **Fill in your library** visits each of their pages once, without your logins, and adds what a new save would have: a picture, a description, whether it is an article or a video, and facts such as the author or the channel. It only fills blanks: a description, picture or type you set yourself stays as it is, and a value you deliberately cleared stays hidden. It can also keep an article's page text if you have turned that on.

Like the broken-link check, it needs access to all sites, and asks only when you click. It reads a few pages at a time, waits between two visits to the same site, skips addresses on your own network and the sites you listed under "Never keep page text from", and also checks each link as it goes. When it ends, Activity says how many bookmarks it filled in.

**Keys**: in the full app or side panel, open **Missing details** under **Tidy up**, press `l` to enter the place, then Tab to **Fill in**. In the launcher, type **Go to Missing details** to open it even when the sidebar row has gone.

**Mouse**: click **Missing details** under **Tidy up**. A check mark means a run finished with no bookmarks left to try; it stays until you've seen the results and moved on. The row stays while you look at the results, then leaves when you go somewhere else. Unseen results leave the sidebar after seven days. The count includes only bookmarks missing a cover or description that Fill in can visit and has not tried at their current address. In the full app, the invitation's **Fill in** leads there too; **Not now** closes just the invitation. In Settings, **Copies**, **Open Missing details** opens the place even when there’s nothing left to try. To fill in as part of importing, leave **Fill in covers and descriptions** ticked in the import preview.

Once Fill in knows how many pages to check, it shows the page count and percentage above the progress bar. The summary counts bookmarks, not pages. If some pages **Seem gone**, choose **Open Broken links** to check them. Expand a group below to see its bookmarks.

Beside **Worth another try**, click **Retry all** or Tab to it and press Enter. You can leave the group closed. The number on the button counts bookmarks Manicule can retry. If two bookmarks point to the same page, **Retry all 2** checks one page for both.

**Cancel** stops the run. **Resume** continues the same run, even after a restart. **Fill in** starts a fresh run for untried bookmarks. **Retry all** replaces the stopped run with a fresh retry unless there’s nothing left to retry. In that case you can still resume the stopped run.

If you say no to access, nothing is filled in and everything else stays as it was. Rows get their pictures as each page is read, not only at the end. When no picture is available, the row shows a site tile instead. A link check from the run can help you find broken links, but it does not change the bookmark’s saved details.

**Example**: you imported 400 bookmarks from Pocket. Click **Fill in**, and over the next minutes their rows get pictures and descriptions. Ten sites refused the visit; open **Turned away** to see those bookmarks.

### Fill while visiting

In **Missing details**, turn on **Also fill in as I visit** to fill missing card details when you visit a bookmarked page. Chrome asks for access to all sites if Manicule does not already have it. Manicule reads the page you already opened, even if you're signed in: it doesn't fetch it again, keep its text, or read sites on your never-keep list. The switch starts off. Turning it off stops visit fill without changing details already found. Removing access turns it off too; giving access back doesn't turn it on again.

Opening the toolbar popup on a bookmarked page can fill its card even with the switch off. The toolbar click gives Manicule temporary access to that tab.

## Review automatic types
<!-- guide: commands typeReview.preview typeReview.apply -->

If a bookmark is missing from **Articles**, open **Missing details** and choose **Review automatic types**. This works even when Fill in has nothing left to do. Manicule checks saved text without visiting any sites. It shows why it would change a Link to an Article or an Article to a Link. Types you chose or cleared yourself stay out of the review.

**Keys**: in the launcher, run **Go to Missing details**. Tab to **Review automatic types** and press Enter. Use Tab to move, Space to tick a box and Enter to press a button. Esc closes the review.

**Mouse**: if **Missing details** isn't in the sidebar, go to Settings, **Copies**, **Open Missing details**. Click **Review automatic types**.

1. If there isn't enough saved text, tick just the pages you want to check and choose **Verify online**. This needs access to all sites, respects your Fill in exclusions and reads without your logins. It doesn't change any types. **Cancel verification** returns to the saved evidence.
2. Tick the suggested changes you want to keep, up to 50 at a time. Choose **Apply selected**. The results show what changed, what Manicule skipped and what failed. Choose **Done** to close the review.
3. To reverse a correction, open **Activity** (`g` then `u`) and choose **Undo edit** for that batch.

**Example**: an essay saved as a Link shows **Link → Article** after verification. Tick it and apply the change. It now appears in **Articles** and in a search for `type:article`.
