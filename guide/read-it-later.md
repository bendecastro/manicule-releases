# Read it later

Back to the [guide](README.md).

## Add a page to your reading queue
<!-- guide: commands item.readLater readLater.toggle readLater.page page.readLater -->

Read later puts a page in your reading queue. It works on bookmarks and on remembered pages. A page you do not read within 30 days drops out of the queue on its own, so the queue never fills up with things you will not read. Dropped pages stay saved. Marking bookmarks or remembered pages Read later also reads them in the background, where Manicule may read the site, to fill in a missing cover or description and, if you keep page text, an article's missing text; one mark reads at most the first 50 pages.

**Keys**: `r` turns Read later on or off for the bookmark you are on, or for every selected one. In the [filing panel](save-a-page.md), `Alt+R` does the same. You can also set a browser-wide shortcut for **Read later this page** (see [Keys](keys.md#global-shortcuts)): it marks the page, with no form, and pressing it again within a few seconds takes it back.

**Mouse**: right-click a bookmark and choose **Read later**. When all the chosen pages are marked, the book shows a minus. Choose **Remove from Read later** to take them out of the queue without marking them read or deleting them. Press `u` to undo. For the page you are on, click Manicule's icon in the toolbar, then **Read later**; or turn on **Read later** in the filing panel as you save.

**Example**: a long article turns up at work. Press `Alt+Shift+S`, then `Alt+R`, then `Enter`. Tonight it is waiting in Read later.

Open the toolbar popup to check the page without changing it. The card says **In Read later** after the folder name or **Remembered**. If you have several bookmarks for the same address, the card shows only the one it names. Choosing **Read later** marks them all.

When you are on a page marked Read later, its row shows an open book and the reading time, for example "Read later · 12 min". An article you can resume shows the time left, for example "19 min left". Details and the Reading time sort use the full time.

## Choose what to read next
<!-- guide: commands goTo.readLater item.upNext upNext.toggle upNext.move; places Read later, Up next -->

**Read later**, just below **Reminders** in the places panel, lists your queue in three parts: **Up next** (up to five pages you want to read first), then the rest of the queue, newest first, then **Dropped from queue**. This last group starts folded. Manicule remembers whether you leave it open or closed, even after it empties. The heading adds up the minutes shown for Up next and the rest of the queue. Pages with no known time count as pages only. Up next shows its own time left here and on New Tab.

To search just the queue, press `/`, then `End` and type your words after the Read later filter. Replacing the filter searches beyond the queue, so even finished pages can appear, without queue headings.

![Read later with one page in Up next and two more in the queue](images/read-later.png)

**Keys**: `g` then `r` goes to Read later. `R` (Shift and `r`) puts a page in Up next or takes it out. In Read later, `J` and `K` move a page down or up in Up next. On New Tab's Up next rows, `r` takes the mark off, `c` marks the page read and `f` favorites it. To sort any list by reading time, press `s` then `r`; for queue order, `s` then `q`.

**Mouse**: open **Places** and click **Read later**. Right-click a page and choose **Up next**. Click **Dropped from queue** to unfold it.

**Example**: five articles sit in your queue. Press `R` on the two you want first; they move to Up next. Use `J` to put the shorter one second.

## Continue from another browser

If you stopped partway through an article in another browser joined to this library, look for [Continue](get-around.md#continue-from-another-browser) on New Tab with the box empty. Click **Resume at N%** or focus it and press `Enter` to open the saved passage in a new Manicule tab. The suggestion appears only when this browser has both the reading position and the article text. It can also offer a [stack](group-tabs-into-a-stack.md#continue-with-a-stack).

Click **Dismiss** or press `:` on the suggestion and choose **Dismiss Continue**. This hides just this suggestion in this browser profile, even after a restart. It leaves your reading position and other browsers alone. Read further in the other browser and the article can appear again. Removing **Continue reading** doesn’t turn off **Continue**.

## Pick up an unfinished article

**Continue reading** under **Smart collections** lists articles marked **Resume at N%**, most recently read first. It includes bookmarks and remembered pages, even if you never put them in Read later. Finish an article and it leaves the list. Stop partway through a reread and it comes back.

**Keys**: press `/` and type `is:reading` to find the same articles. Move into the results with `↓`, then press `s` followed by `p` for **Reading position**, the most recently saved place first.

**Mouse**: open **Places**, then **Smart collections**, and click **Continue reading**. If you changed the order, click **⋯** beside the list's title and choose **Reading position** under **Sort**. Point to an article and click **Resume at N%** to return to the passage marked “You stopped here”. If this computer doesn’t have the page text, **Open** takes you to the website instead.

**Example**: you stopped halfway through a bookmarked essay yesterday. Even if you delete the smart collection, `is:reading` still finds the essay. Deleting the collection doesn’t clear your place.

## Mark a page read
<!-- guide: commands readLater.markRead -->

Marking a page read takes it out of the queue and Up next. The page stays saved.

**Keys**: in Read later, `c` (Done) marks the page, or every selected page, read; elsewhere too, on a page with no due date. Reading to the end of an article in Manicule's reader marks it read on its own (see [Look closer at a bookmark](look-closer-at-a-bookmark.md#read-watch-or-view-a-bookmark)).

**Mouse**: in Read later, point at each page and tick its box, then click **Done** in the bar above the list.

**Example**: you finish an article in the browser. Back in Read later, press `c` on it. The change bar says `Marked "Radishes" read`, with Undo.

Read later on a page you have not saved does not make a bookmark. Manicule keeps the page on its own, in Read later and in Remembered, and moves it to Trash 30 days after you last used it. To keep it for good, press **Remember** or **Bookmark this** on it (see [Keep a page without bookmarking it](remember-a-page.md)).

Change how long these last in Settings, Saving and keeping, **Clean up what you set aside**.
