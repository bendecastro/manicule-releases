# Keep a page without bookmarking it

Back to the [guide](README.md).

## Remember a page
<!-- guide: commands remember.page remembered.add -->

Remember keeps a page in Manicule without adding it to your browser's bookmarks. Use it for pages you may want again but do not want to file: a product you looked at, an answer you found. You can search for a remembered page like a bookmark. It is forgotten a year after you last opened it: it goes to Trash, where you can still restore it. A page you only marked Read later or set a reminder for, without saving it, is kept the same way but leaves sooner, 30 days after you last used it or after its day; Remember keeps it for the full year.

Manicule only remembers a page when you ask. It never collects pages by itself.

**Keys**: in the toolbar popup, `Alt+B` remembers the page. You can also set your own browser-wide shortcut for **Remember this page** (see [Keys](keys.md#global-shortcuts)); it remembers the page at once, shows a ✓ on Manicule's icon, and pressing it again within a few seconds takes it back.

**Mouse**: click Manicule's icon in the toolbar, then **Remember**. The message below the search box says how long the page is kept, with **Undo**, and the popup closes by itself after five seconds. Pointing at or focusing **Undo** or the footer keeps it open. The timer starts again when you leave, unless you’ve continued working in the popup. If you already opened **Save to…**, **Remember** is beside **Save**. Closing the popup or pressing `Esc` after **Remember** does not cancel it. Use **Undo** or `Ctrl+Z` to take it back.

**Example**: you compare three kettles in three tabs. On each, click Manicule's icon, then **Remember**. A month later, search for `kettle` and all three come up, without three bookmarks cluttering your folders.

A page is either a bookmark or remembered, never both.

## See and tidy remembered pages
<!-- guide: commands goTo.remembered remembered.bookmark remembered.bookmarkPages remembered.edit remembered.expire remembered.trash; places Remembered -->

**Remembered** in the places panel lists every remembered page, the one forgotten soonest first. In that list each page has a brain icon and a countdown, “Forgotten in 3 months”; hover over it for the date. Among search results a remembered page says “Remembered”, and its countdown shows when you are on the row. A search by forgetting date shows the countdown on every row. The countdown changes to a warning colour in the last two weeks. When that day comes Manicule moves it to Trash and Activity lists "Forgotten: N remembered pages", with Undo; search `expires:<7d` finds the pages forgotten within a week. Press `l` to see the date beside the countdown in details. It’s the day the page will be forgotten, not its due date.

**Keys**: `g` then `m` goes to Remembered. A remembered page takes the bookmark keys: F2 renames it, `f` favorites it, `z` sets a reminder, `t` tags it, `e` edits its details and `d` moves it to Trash. `b` makes it a real bookmark (**Bookmark this**), and so does moving it into a folder with `m` or cutting and pasting it (`x`). With several selected, each key acts on all of them.

**Mouse**: open **Places** and click **Remembered**. Right-click a row, or use its menu, for **Bookmark this**.

**Example**: one of the kettles turns out to be the one you want. Go to Remembered with `g` `m`, move to it, and press `b`. It becomes a bookmark in your default save folder and is not forgotten now.

If you later delete that bookmark in the browser, the page goes back to Remembered rather than to Trash.
