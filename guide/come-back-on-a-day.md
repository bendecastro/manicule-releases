# Come back to something on a day

Back to the [guide](README.md).

## Set a reminder for a bookmark
<!-- guide: commands item.snooze due.snooze page.snooze due.page -->

A reminder gives a bookmark a due date. You can see it in **Reminders** right away. When it’s due, it also appears on New Tab if you use Manicule there. There are no pop-up notifications.

**Keys**: press `z`, then `t` for Tomorrow, `w` for Next week, `p` to pick a date, or `n` for None (no due date). With several bookmarks selected, all of them get the same date. In the [filing panel](save-a-page.md), `Alt+Z` opens the same menu. In the toolbar popup, choose **Set reminder…**, then the same letters.

Check the page name or number of pages in the menu before choosing. Tomorrow and Next week show the weekday and date. Next week is next Monday, so on Sunday both choices mean tomorrow. Pick a date shows the weekday below the field. Press `Esc` to cancel.

In the Launcher, type `remind` or `snooze` to find the choices, including **Clear reminder**.

After you set the date, **Reminder set** tells you where to look when it’s due and offers **Undo**. The date stays on the row even when you move to another page.

**Mouse**: right-click a bookmark, or open its row menu, and choose **Set reminder…**. With several selected, choose **Set reminder…** in the bar above the list, or under its **⋯** (More). In a narrow list, look for the bell with a small **z**.

Setting a reminder on a page you have not saved does not make a bookmark: Manicule keeps the page on its own, in Reminders and in Remembered, and moves it to Trash 30 days after its day. The length is the setting **Clean up what you set aside** in Settings, Saving and keeping.

**Example**: a concert's tickets go on sale next Friday. Bookmark the ticket page, press `z` then `p`, and pick Friday. On Friday morning the page is in Reminders and at the top of New Tab.

## See what is due and mark it done
<!-- guide: commands goTo.due item.done due.clear due.expire; places Reminders -->

Open **Reminders** (the bell) with `g` then `z`. The heading counts all reminders. The places panel says **3 due now** if three pages are in **Due now**, the group shown on New Tab. **Upcoming** lists future dates, starting with times later today.

On your first visit, the first visible page has focus. More than three days late? Press `k` from that page to reach **Overdue** at the top. If everything is overdue, you start there. Click the heading or press `Enter` or `Space` to show or hide those rows. Manicule remembers your choice, even if the group empties. A link to **Overdue** opens it just for that visit. When the group is open, press `j` from its heading to reach the first page. You can also search for `is:overdue`.

By default a bookmark’s due date clears 30 days after its due day. You can undo that in Activity.

![Reminders shows one folded Overdue item, two Due now and one due tomorrow.](images/due.png)

**Keys**: If you miss `g`, `z` opens **Set reminder** instead. Press `Esc` to cancel. On a due bookmark, `c` (Done) clears its due date, `z` changes its reminder and `d` deletes it. These keys work on New Tab's Reminders rows too, and `u` takes the change back. To sort any list by due date, press `s` then `u`.

**Mouse**: open **Places** and click **Reminders**. Right-click a bookmark and choose **Done**, or select several and click **Done** in the bar above the list.

**Example**: you open a new tab and see the ticket page under Reminders. You buy the tickets, then press `c` on the row; it leaves Reminders.

On a bookmark with no due date, `c` marks it read instead, anywhere; in Read later it always does. See [Read it later](read-it-later.md).
