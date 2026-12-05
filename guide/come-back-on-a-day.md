# Come back to something on a day

Back to the [guide](README.md).

## Snooze a bookmark until a day
<!-- guide: commands item.snooze due.snooze page.snooze due.page -->

Snooze gives a bookmark a due date. Until that day it stays out of the way. On that day it shows in **Due**, and on New Tab, until you deal with it. There are no pop-up notifications: you see it the next time you look at Due or open a new tab.

**Keys**: press `z`, then `t` for Tomorrow, `w` for Next week, `p` to pick a date, or `n` for None (no due date). With several bookmarks selected, all of them get the same date. In the save form, `Alt+Z` opens the same menu.

**Mouse**: right-click a bookmark, or open its row menu, and choose **Snooze…**. With several selected, click **Snooze…** in the bar above the list.

Snooze on a page you have not saved does not make a bookmark: Manicule keeps the page on its own, in Due and in Remembered, and moves it to Trash 30 days after its day. The length is the setting **Clean up what you set aside** in Settings, For later.

**Example**: a concert's tickets go on sale next Friday. Bookmark the ticket page, press `z` then `p`, and pick Friday. On Friday morning the page is in Due and at the top of New Tab.

## See what is due and mark it done
<!-- guide: commands goTo.due item.done due.clear due.expire; places Due, Overdue -->

**Due** lists the bookmarks whose day has come, sorted by due date. It always shows in the sidebar, even with nothing due. New Tab shows the same bookmarks at the top, and hides the section when nothing is due.

A bookmark more than 3 days past its day moves to **Overdue**, under Due in the sidebar. Overdue shows only when it has something in it, and it is not counted anywhere else. `c` and `z` work there as in Due. If you leave it, 30 days after its day the due date clears on its own (Activity says so, with Undo).

![Due in the full app, listing two overdue bookmarks](images/due.png)

**Keys**: `g` then `d` goes to Due. On a due bookmark, `c` (Done) clears its due date, `z` snoozes it again and `d` deletes it. These keys work on New Tab's Due rows too, and `u` takes the change back. To sort any list by due date, press `s` then `u`.

**Mouse**: click **Due** in the sidebar. Right-click a bookmark and choose **Done**, or select several and click **Done** in the bar above the list.

**Example**: you open a new tab and see the ticket page under Due. You buy the tickets, then press `c` on the row; it leaves Due.

On a bookmark with no due date, `c` marks it read instead, anywhere; in Read later it always does. See [Read it later](read-it-later.md).
