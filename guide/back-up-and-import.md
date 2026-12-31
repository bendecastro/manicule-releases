# Back up and import

Back to the [guide](README.md).

## Back up your library
<!-- guide: commands state.preview state.replace state.add state.sideFiles -->

Your bookmarks themselves live in the browser. Between your computers, the library carries them (see [Share your library](settings.md#share-your-library-with-your-other-browsers)); a browser not connected to a library keeps its own. Manicule's extras (tags, notes, favorites, due dates, the reading queue, Trash, smart collections, kept page text and your settings) live in Manicule. A backup file holds all of these, so you can bring them back on this computer or move them to another. It holds no full copies.

A Manicule backup includes your saved sort orders for **Duplicates**, **Broken links** and **Missing details**. If an order is waiting to reach the library, the backup still uses the previous saved order, if any. Opening or closing the Details section stays on this browser.

**Keys**: in Settings, Tab to **Export** and press `Enter`.

**Mouse**: open Settings, **Backup**.

- **Export** starts a download named `manicule-everything` and the date, as JSON or, with page text or images, ZIP. Beside the button, check the filename, how many bookmarks and remembered pages it holds, how many are in Trash and what was left out.
- **Export bookmarks only (HTML)**, under **More about this**, names the HTML download beside the button. Other browsers and bookmark services can import this file of bookmarks with tags and notes.
- **Import** reads a Manicule file back. It first shows what would change. A remembered page you have bookmarked or deleted for good since the backup is not brought back; the preview lists it under **Left out**, with the reason. If the file would send searches to another site, or brings a search provider of its own, **Search sites from this file** names each provider and its site. Then choose how to import:
  - **Add to what is here**: adds what this browser lacks. For a page in both, the version changed more recently wins. A bookmark you have deleted here since the backup stays deleted and is listed under **Left out**. If the backup has a later change to it, Add brings it back. Stacks are added as separate copies, even if you already have them. Search providers come without the file’s suggestion choices: choose those in Settings, **Search providers**. Undo takes the pages back.
  - **Replace everything**: available only if this browser hasn’t joined a library. Check the list of Manicule records you’ll lose, and the sites searches and suggestions would use: here the file’s suggestion choices come too. Chrome bookmarks stay in their folders. If there’s data here, choose **Save a safety copy** and check your downloads for the named JSON or ZIP before **Import now**. The copy leaves out full copies and won’t put bookmarks back in their old folders.
- With the helper set up, **Scheduled backup** saves two files every day or every week on its own: the Manicule file and your bookmarks as HTML. By default, it runs daily and keeps the last 14 of each. Without the helper it waits for setup. If a backup succeeded before and the helper goes away, the next scheduled backup reports a failure. **Back up now** always tries, even when the schedule is **Off**. The schedule and **Copies kept** are set in each browser; your library does not carry them.

When **Last backup** says how many full copies it left out, choose **Show bookmarks with full copies** or **Show remembered pages with full copies** to see which pages have one now. The results can change after the backup.

**Left out because it’s in Trash here?** You don’t need to import. For a folder, try **Activity → Undo delete** in the browser where you deleted it, before restoring any of its pages. For a single page, use **Trash → Restore**.

**What happens to Trash?** In a browser that hasn’t joined a library, missing bookmarks from the file’s Trash go into **Trash**. Choose **Restore** there to bring one back. If the same bookmark is still live here, it stays live. Another bookmark with the same address doesn’t count. In a browser that has joined a library, **Add** lists bookmarks in Trash only in the file under **Left out** rather than sending those deletions to the library.

If the Manicule file is too large for **Import**, **Export** and **Save a safety copy** name the limit and download nothing. A failed safety copy stops Replace. A scheduled backup or **Back up now** reports a failure but still writes both files unless there are too many entries to zip.

**Example**: before reinstalling your computer, click **Export**. Afterwards, install Manicule, then **Import** the file and choose **Add to what is here**: live bookmarks this browser lacks come back in Unsorted. If the browser uses Chrome's own bookmark sync, sign in first so those bookmarks come back in their folders; a browser connected to a library has that sync turned off. Full copies are not in that file: they survive only in a library folder that is also on another computer or drive.

To restore a scheduled backup into an empty browser, import the `manicule-everything` file first, then the `bookmarks` file. The first brings back everything Manicule holds except full copies, with its live bookmarks in **Unsorted**, not in their old folders. The second adds the remaining bookmarks under **Imported**, in their folders. The other way round, most bookmarks come in twice.

A backup file holds the address, title and folder of each bookmark Manicule has data for (in a browser connected to a library, normally every bookmark); Import puts missing live bookmarks into Unsorted. Bookmarks Manicule holds nothing about, your permissions and your shortcuts are not in it. Full copies are not in it either: without a library, those in this browser are lost when you remove Manicule or the browser profile (see [Keep a whole page](look-closer-at-a-bookmark.md#keep-a-whole-page)).

## Bring bookmarks from another app
<!-- guide: commands import.preview import.apply import.undo -->

Import can also read bookmarks from other browsers and bookmark services. It recognises the file by what is in it. Bookmarks go into a new **Imported** folder in Other bookmarks, except Raindrop’s Unsorted pages, which go to **Unsorted**. When the folder is created, **Open Imported** opens it in a new tab. Return to Settings for **Undo import**. When the file says when you added a bookmark, Manicule shows that date instead of the day you imported it.

You can import:

- a bookmarks file (HTML) from Chrome, Firefox, Raindrop, linkding or similar;
- a Raindrop CSV export: its collections become folders, and its tags, notes, pictures and favorites come too;
- a Karakeep or Linkwarden export: lists and collections become folders;
- a Pocket export: every saved page with its tags and the date it was saved.

An old Manicule backup zip of Markdown files is refused; export a Manicule file instead. Pages you already have are skipped, and your own tags and notes are never overwritten. Unread and archived pages from linkding, Karakeep and Pocket get the tags `unread` and `archived`. Files over 32 MB are refused.

**Keys**: Tab to **Import** and press `Enter`. After **Add**, press `Shift+Tab` until **Open Imported** has the focus, then `Enter`.

**Mouse**: open Settings, **Backup**, click **Import**, and choose the file. Check the preview, then confirm. The preview's **Fill in covers and descriptions** box is ticked: confirming then asks the browser for access to all sites and, once the bookmarks are in, [fills them in](#fill-in-your-library). Say no, or untick the box, and the bookmarks are imported as they are.

**Example**: you are moving from Raindrop. Export a CSV from Raindrop, then in Manicule click **Import** and choose it. The preview says how many bookmarks and folders will be added and which are already here. Confirm, and your Raindrop collections appear under Imported.

If your bookmarks change between the preview and confirming, Manicule changes nothing and asks you to preview again.

## Fill in your library
<!-- guide: commands goTo.missingDetails fillIn.start fillIn.cancel fetchPage.start fetchPage.progress fetchPage.cancel item.fetchPage; places Missing details -->

Bookmarks you made before Manicule, or brought in from another app, often have no picture or description. **Fill in your library** visits each of their pages once, without your logins, and adds what a new save would have: a picture, a description, whether it is an article or a video, and facts such as the author or the channel. It only fills blanks: a description, picture or type you set yourself stays as it is, and a value you deliberately cleared stays hidden. It can also keep an article's page text if you have turned that on.

Like the broken-link check, it needs access to all sites, and asks only when you click. It reads a few pages at a time, waits between two visits to the same site, skips addresses on your own network and the sites you listed under "Never keep page text from", and also checks each link as it goes. When it ends, Activity says how many bookmarks it filled in.

**Keys**: in the full app or side panel, open **Missing details** under **Tidy up** in the places panel, press `l` to enter the place, then Tab to **Fill in**. In the launcher, type **Go to Missing details** to open it even when it is no longer listed.

**Mouse**: click **Missing details** under **Tidy up**. A check mark means a run finished with no bookmarks left to try; it stays until you've seen the results and moved on. The row stays while you look at the results, then leaves when you go somewhere else. Unseen results leave the places panel after seven days. The count includes only bookmarks missing a cover or description that Fill in can visit and has not tried at their current address. In the launcher, **Go to Missing details** opens the place even when there’s nothing left to try. To fill in as part of importing, leave **Fill in covers and descriptions** ticked in the import preview.

Once Fill in knows how many pages to check, it shows the page count and percentage above the progress bar. The summary counts bookmarks, not pages. If some pages **Seem gone**, choose **Open Broken links** to check them. Click a group heading or press Enter on it to show or hide its bookmarks. Manicule remembers which groups you opened in this browser. Select all skips hidden bookmarks.

Press `s` or click **⋯** by the heading to sort each group by **Date added**, **Site** or **Folder**. Missing details [remembers this order](clean-up.md#remove-duplicates).

Beside **Worth another try**, click **Retry all** or Tab to it and press Enter. You can leave the group closed. The number on the button counts bookmarks Manicule can retry. If two bookmarks point to the same page, **Retry all 2** checks one page for both.

**Cancel** stops the run. **Resume** continues the same run, even after a restart. **Fill in** starts a fresh run for untried bookmarks. **Retry all** replaces the stopped run with a fresh retry unless there’s nothing left to retry. In that case you can still resume the stopped run.

If you say no to access, nothing is filled in and everything else stays as it was. Pictures arrive as each page is read, not only at the end: in a bookmark’s details and in the **Images** and **Videos** collections. When an image or a video has no picture, a site tile shows instead. A link check from the run can help you find broken links, but it does not change the bookmark’s saved details.

**Example**: you imported 400 bookmarks from Pocket. Click **Fill in**, and over the next minutes they get pictures and descriptions. Ten sites refused the visit; open **Turned away** to see those bookmarks.

### Fetch page: one page or a few

**Fetch page** does the same for just the pages you choose, bookmarks and remembered pages alike, whenever you ask. It reads each page once and adds only what is missing: the picture, the description, the type, and the page text if you have turned that on. It never replaces anything, not even the title.

**Keys**: focus a bookmark, or select several, press `:` and type **Fetch page**. It is also in the row's menu (`Shift+F10`).

**Mouse**: right-click a bookmark and choose **Fetch page**. With several selected, it is also under **More** (`⋯`) on the selection bar.

A bar above the list counts the pages as they are read, with **Cancel**. Then it says what happened to each page you chose: filled in, nothing to add, could not be read, and so on. Pages it had not reached when it was interrupted are "without a result". If all went well it leaves by itself; otherwise it stays until you click **Close**. Folders are skipped. One Fetch page runs at a time.

If a page is open in a tab that Manicule may read, Fetch page reads it there. Otherwise it visits the page without your logins, and that needs access to all sites. When access is missing, the bar says how many pages needed it and offers **Allow access to all sites**. After you allow it, choose the same pages and **Fetch page** again: what was already filled in stays.

**Example**: a bookmark has no picture because its site was down when you saved it. Right-click it, choose **Fetch page**, and the picture and description appear in its row.

### Fill while visiting

In **Missing details**, below the list, turn on **Also fill in as I visit** to fill missing card details when you visit a bookmarked page. Chrome asks for access to all sites if Manicule does not already have it. Manicule reads the page you already opened, even if you're signed in: it doesn't fetch it again, keep its text, or read sites on your never-keep list. The switch starts off. Turning it off stops visit fill without changing details already found. Removing access turns it off too; giving access back doesn't turn it on again.

Opening the toolbar popup on a bookmarked page can fill its card even with the switch off. The toolbar click gives Manicule temporary access to that tab.

## Review automatic types
<!-- guide: commands typeReview.preview typeReview.apply -->

If a bookmark is missing from **Articles**, open **Missing details** and choose **Review automatic types** below the list. This works even when Fill in has nothing left to do. Manicule checks saved text without visiting any sites. It shows why it would change a Link to an Article or an Article to a Link. Types you chose or cleared yourself stay out of the review.

**Keys**: in the launcher, run **Go to Missing details**. Tab to **Review automatic types** and press Enter. Use Tab to move, Space to tick a box and Enter to press a button. Esc closes the review.

**Mouse**: if **Missing details** isn't in the places panel, open it from the launcher. Click **Review automatic types**.

1. If there isn't enough saved text, tick just the pages you want to check and choose **Verify online**. This needs access to all sites, respects your Fill in exclusions and reads without your logins. It doesn't change any types. **Cancel verification** returns to the saved evidence.
2. Tick the suggested changes you want to keep, up to 50 at a time. Choose **Apply selected**. The results show what changed, what Manicule skipped and what failed. Choose **Done** to close the review.
3. To reverse a correction, open **Activity** (`g` then `u`) and choose **Undo edit** for that batch.

**Example**: an essay saved as a Link shows **Link → Article** after verification. Tick it and apply the change. It now appears in **Articles** and in a search for `type:article`.
