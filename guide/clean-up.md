# Clean up

Back to the [guide](README.md).

## Delete and restore
<!-- guide: commands item.delete bookmark.delete trash.restoreBookmark trash.restoreBookmarksInto item.restoreTo item.restore trash.listStacks trash.restoreStack goTo.trash trash.empty trash.previewPurge trash.purge; places Trash -->

Deleting a bookmark removes it from the browser. Its tags and note wait in **Trash**, in case you want it back. Deleting a folder deletes everything in it. The notice and **Activity** show how many bookmarks went with it, including those in subfolders. **Undo** and **Restore** keep each bookmark’s original date added.

To bring back a folder, try **Undo** in the notice or **Activity** (`g` then `u`) → **Undo delete** in the browser where you deleted it. Try this before restoring individual pages. Restoring a page or deleting it for good can stop the whole folder’s Undo. If Undo is unavailable, restore the remaining pages one at a time in **Trash**.

**Keys**: `d` deletes the bookmark or folder you are on, or everything selected. `g` then `t` goes to Trash. In Trash, `r` or `Enter` restores a page to where it was; the row you are on says where that is. In Places, a hollow bar marks the folder. A hollow dot means the folder is further inside. To restore into another folder, cut it with `x`, go to that folder and paste with `p`.

**Mouse**: point at a row and click its delete button, or right-click it and choose **Delete**. In Trash, point at a row and click **Restore**, or **Restore to…** to choose the folder. In a narrow window, **Restore to…** is under the row's **⋯**.

**Example**: you delete an old recipe and regret it a week later. Press `g` `t`, find it, and press `r`. It is back in its folder with its tags and note.

Nothing leaves Trash on its own. Saving the same page again makes a new bookmark; its old tags and note stay in Trash.

Use **Restore** on a forgotten stack to bring back its folders and remaining bookmarks. This works only in the browser that forgot it, even after its Undo is no longer available in Activity. Bookmarks you already restored or deleted for good are not copied again.

To delete for good, press `d` on a row in Trash, or empty all of it: click **⋯** beside the heading and choose **Empty Trash** (or `:` then `empty trash`). Manicule first lists every bookmark or stack it would delete, with the count, and deletes only that list once you confirm. Bookmarks deleted for good leave the Trash on every computer and cannot be restored. If the Trash changed in the meantime, for example another computer brought a bookmark back, nothing is deleted and the list is shown again.

## Undo a change
<!-- guide: commands undo redo changeset.undo -->

Almost every change in Manicule can be taken back: a delete, a move, a tag, a reminder. If the row itself doesn’t show the change, look for **Undo** in the list heading, at the top of details when they cover the list, or just below search on New Tab. The bar names the page you edited or marked read. It stays for 8 seconds. Point at the bar or focus **Undo** to keep it there. When both leave, you have another 8 seconds.

**Keys**: `u` (or `Ctrl+Z`) undoes your last change, in any Manicule page or tab; press it again to go one more change back. `U` (or `Ctrl+Shift+Z`, and `Ctrl+Y` outside macOS) redoes what you undid. The result names the change even after you reload. A new change of yours ends what can be redone. Keys typed in a text field are the field's own. Changes made by agents are not undone by these keys.

**Mouse**: click **Undo** in the bar to take back that change. To see what `u` and `U` would do, open **Commands** (`:`). **Undo** and **Redo** name their next changes, even when you’re on another bookmark. To choose a different change, open **Activity**.

If you renamed a bookmark or folder or changed a bookmark’s address after saving, importing, pasting, restoring or creating it, Undo refuses to remove it. The whole Undo stops and names the current title, or the address if untitled. Put the original title or address back to undo the change from **Activity**. A title you emptied does not stop the Undo.

**Example**: you moved twenty bookmarks into the wrong folder. Press `u`; all twenty go back where they were. Press `U` and they move again.

## See every change in Activity
<!-- guide: commands goTo.activity activity.kind activity.undoable activity.clearFilters; places Activity -->

**Activity** lists every change from the last 30 days, newest first: who made it (you, Manicule, or an agent by the name it gave, which Manicule cannot check), what changed and when. The change you are on, or point at, has **Undo**, or **Redo** once undone; when neither is possible, the row says why. This is where you undo a change an agent made. In a joined library at compatibility level 3, Activity also shows shared summaries labelled **Another browser**. A shared summary can link to an item when it arrives here, but only the browser that made the change can Undo or Redo it. This includes summaries of automatic changes. Local Undo and Redo work without the helper. A detected profile copy must rejoin and cannot use the original browser’s Undo data. A local change carries a warning until its shared summary has been checked in the library.

After you settle a sync conflict, Activity shows which version you chose and the bookmark’s name at the time. This records your choice, not whether another browser received it.

To see fewer changes, click **⋯** beside the heading. **Kind…** shows one kind of change, such as Delete or Rename, and **Can be undone** shows only what you can still take back. You can also type either in the launcher while you are in Activity. A line above the changes says what is shown; its **Clear filters** brings every change back, and so does leaving Activity.

To check a change you made here, open **Delivery** or **Note** under it in the full app or side panel. Press `Enter` to open it, `j` to reach **Refresh** or the suggested action, and `Esc` to close it. Opening the list only reads the result. The shared Activity summary travels separately. Its arrival alone doesn’t confirm the edit.

For automatic changes, settings and changes no longer in Activity, open **Settings › Library › Recent changes**. Choose the change by its time and what changed. A change can have several parts, such as a note and tags. Each has its own result. A profile confirms the whole change only after verifying all its parts. The last part’s time tells you when it finished.

- **Saved here** means the change was saved in this browser. **Waiting to share** means it is safe here but still queued. **Written to library** means the edit reached the folder.
- **Applied by** names a profile that verified the edit and gives its verification time. Match the ID with **Settings › Library › This profile’s delivery ID** there, not the contribution ID in Privacy. The last successful check is when this browser checked the library.
- **Not confirmed** means there is no confirmation yet, even if the other profile is online. **Refresh** checks again. If a check fails, earlier results are **Historical**. Use **Retry** or follow the review button to resolve the hold.
- **Superseded** means a newer change replaced that part. **No longer tracked** means the evidence expired or was removed. **Unknown** means Manicule cannot identify the result with certainty.

If you wiped a browser profile, Manicule can’t tell whether it’s gone or just quiet. In **Settings › Library › Other profiles**, check the delivery ID and when it was last seen. Choose **Forget this profile**, then **Forget** (`Enter` to confirm, `Esc` to cancel). This stops waiting for that ID in this browser profile only. It doesn’t delete anything or disconnect another browser. Repeat in each profile that still lists the old ID. If the profile sends new evidence it can appear again, but its old confirmations stay historical.

When an agent asks for a large or destructive change, it waits at the top of Activity as a plan. **Discard** cancels it, so the agent cannot apply it. A plan that needs your click (by default, replacing your whole library from a file or clearing search learning; Settings, Agents, **Require a click in Manicule** picks which) also has **Apply**: it runs only when you click it. The number beside Activity in the places panel counts the plans waiting.

**Keys**: `g` then `u` goes to Activity. There, `j` and `k` move between the buttons and `Enter` presses one.

**Mouse**: open **Places**, then **Tidy up**, and click **Activity**.

## Remove duplicates
<!-- guide: commands goTo.duplicates duplicates.preview duplicates.apply; places Duplicates -->

Open **Duplicates** under **Tidy up**, or type `duplicates` in the launcher. Each page is listed once, with its copies under it. A copy shows its folder, and its title if that differs. The copy you are on, or point at, adds its date, tags and note as far as they fit. Press `Enter` or click a copy to open it. Press `d` or click its **Remove** button to send just that copy to Trash.

To change the order, press `s`, or click **⋯** beside the heading, and choose **Largest group**, **Folder** or **Date added**.

**Duplicates**, **Broken links** and **Missing details** each remember their own order. A change from another window or computer takes effect when you return to the list. A private window changes the order only for this visit.

If you’ve joined a library and the helper answers but the folder is unavailable, your choice waits in this browser, even after a restart. If the helper doesn’t answer, a new choice lasts only for this visit. A choice already waiting still counts. If you rejoin the same library, waiting choices carry over only if settings sharing was already active there.

1. Click **Clean up** to see which copies would go to Trash. The safe pile proposes a keeper for copies in one folder or where at most one copy carries anything of its own.
2. Press `Tab` to reach a group and use `←` or `→` to choose a keeper or **Skip this group**. You can change the proposed keeper in **Safe removals**. **Review** starts on Skip. Leave carry-over on to add tags, notes, Favorite and Read later to the keeper, or turn it off to leave the keeper's fields alone.
3. Check how many copies will go to Trash and how many groups will be left. Both counts are beside **Confirm**. Confirm when you are ready, even if some groups are still waiting. Every removed copy keeps its own data in Trash. **Undo** on the result or in Activity takes back the whole clean-up in one step if it is still safe to undo.

When you clear the last group, **Duplicates** stays in **Tidy up** until you leave it.

## Find broken links
<!-- guide: commands goTo.broken linkCheck.start linkCheck.cancel linkCheck.recheck linkCheck.recheckProgress linkCheck.cancelRecheck item.recheck item.useFinalAddress savedCopy.open; places Broken links -->

**Broken links** checks whether your bookmarked pages still work, and lists the ones that are broken, unreachable or too slow to answer. **Page gone** lists broken or unreachable pages except those with a server error. **Could not check** lists timeouts and **Server error** results (500–599); they may still work. **Redirected** lists pages that moved. Each row shows the last result and, for a page that is gone or returned a server error, which copy Manicule keeps: **no copy**, **image copy only**, **text copy only**, or **text copy elsewhere** when the text is not on this machine. With a [full copy](look-closer-at-a-bookmark.md#keep-a-whole-page) on this machine the row says **full copy** where space allows; with one on another machine it says **full copy elsewhere**. In your other bookmark lists such a bookmark says **Page gone** (**Video gone** for a video) or **Server error**; point at those words to read the result and the copy (New Tab does not say whether the copy is on this machine). In Broken links the row you are on, or point at, adds when it was checked and, for a moved page, the address it leads to. The check also finds a picture for bookmarks that have none.

**Check links** counts addresses in this browser’s whole-library check. A failed check includes a timeout. The list shows each bookmark’s last result, including earlier checks. Several bookmarks can share one address.

After a check finds no problems, **Broken links** stays in **Tidy up** until you leave it.

To order each group by **Check date** (newest first), **Site** or **Folder**, press `s`, or click **⋯** beside the heading, and choose one.

To check, Manicule needs access to all sites. It explains why and asks only when you click. If you say no, nothing else changes. The check visits each page without your logins, a few at a time, and skips addresses on your own network, including one-word names such as `http://printer`. When a page has moved, the check follows it, up to five times. A moved page that still works is listed under **Redirected**, not as broken.

To check a page again, point at its row and click **Recheck**, or choose it in the row’s menu (`Shift+F10` or right-click). For several, select the rows and choose **Recheck** in the bar above the list. Only the chosen addresses are checked. While Recheck runs, rows keep their last result until a new one is stored; they may move to another group or leave the list. Use **Cancel Recheck** to stop. Recheck does not edit your bookmarks and has no Undo.

**Use final address**, on the row of a moved page, changes the bookmark to the address it leads to. **Already saved** means another bookmark has that address. Changing it keeps both bookmarks.

**Open saved copy**, on a page marked gone or with a server error, opens its full copy, or else the text Manicule kept of an article. The button is there only when that copy is on this machine. In your other lists the same command is in the row’s menu and in the launcher. `Enter` still opens the address, in case the page is back.

**Keys**: open Broken links from the launcher (`:` then `broken`). Move through the results with the arrow keys.

**Mouse**: open **Places**, then **Tidy up**, and click **Broken links**, then **Allow access to all sites** the first time. The check can be cancelled and resumed later.

**Example**: after a few years, some of your saved shops have closed. Read the result and check what copy you have before deleting a bookmark. If the site timed out or returned a server error, try **Recheck** later.

## Settle sync conflicts
<!-- guide: commands goTo.conflicts syncConflict.answer; places Sync conflicts -->

**Sync conflicts** lists the changes Manicule will not settle on its own while it keeps this browser and your library alike: a bookmark file changed by hand (every hand edit waits here; none is taken in until you answer), a bookmark you changed in this browser while the library changed it too, folders that appeared while Manicule was closed, and two bookmarks it cannot tell apart. Each row says what happened, shows both values, and has one button per answer, such as **Keep this browser's title** or **Keep the library's title**. It shows under **Tidy up** in the places panel only while it lists something.

For a changed file or a conflict copy, read the differences before choosing. One answer covers the whole file. The row tells you which library values stay even if you choose the file. Choosing the file also brings a bookmark back from Trash; choosing the library leaves it there. Neither answer has Undo. If either side changes, read the row again before answering.

**Keys**: open it from the launcher (`:` then `conflicts`). Press `Tab` on a row to reach its first answer. Move with `j` and `k` and press `Enter` on a button.

**Mouse**: open **Places**, then **Tidy up**, and click **Sync conflicts**, then the button for the answer you want.

**Example**: you renamed a bookmark here while another computer renamed it too. The row shows both titles; click the one to keep, and every computer gets it.

## Confirm changes before they are made
<!-- guide: commands goTo.mirrorPreview mirrorPreview.answer -->

**Changes to confirm** is the preview Manicule shows before it makes a change you may not expect: a large change, such as deleting more than 25 bookmarks at once, and bookmarks changed or added in this browser while Manicule was not running. A large change says how many bookmarks it touches, in which folders, and whether it goes into the library or into this browser; it waits until you click **Confirm**. A change found at start shows this browser's value beside the library's, with one button for each. If anything changed since the preview was shown, nothing is written and the preview shows the change again.

**Keys**: open it from the launcher (`:` then `confirm`), or press `Enter` on its entry in **Needs attention**.

**Mouse**: click **Open the preview** on its entry in **Needs attention**, then the button for the answer you want.

**Example**: you deleted a folder of 40 bookmarks in this browser. Manicule waits; the preview says it will delete 40 bookmarks from the library. Click **Confirm** and every computer gets the change.

## See what needs attention
<!-- guide: commands goTo.needsAttention attention.dismiss; places Needs attention -->

**Needs attention** lists things to act on: a helper that needs an update or does not answer, a scheduled backup that failed, stored data the browser may clear or has cleared, and bookmarks that are due. Each row says what happened and has one button to fix it. **Library setup** is an offer, not trouble: once the helper is connected it asks you to [set up or join your library, or stay independent](settings.md#share-your-library-with-your-other-browsers). Two more offers can follow, each until you answer it: **Allow** lets search rank by your browser history, and **Set up** keeps tags and notes as files too, offered after you save one without the helper. You’ll find **Needs attention** just below **Commands** when there’s a problem or an offer, or while it’s open. If only reminders are due, choose **Reminders**. You can still open **Needs attention** with `g n` or the Launcher. The toolbar icon, popup and places panel count rows marked with a warning triangle. Two conflicts in one row count as one warning. Due bookmarks and offers don’t count. Fix the problem and its warning goes away.

**Keys**: `g` then `n` opens it. Move with `j` and `k` and press `Enter` to run the row's button. To hide a row you cannot fix now, press `d` on it (or click its **Dismiss** button, or choose **Dismiss** in the launcher); it comes back if the trouble changes (for example, a backup fails again). Some rows, such as lost stored data, cannot be dismissed.

The separate [Continue](get-around.md#continue-from-another-browser) suggestion uses **Dismiss Continue** in the launcher, not `d`.

**Mouse**: open **Places** and click **Needs attention**, then the button on a row: **Update**, **Retry**, **Open Settings** or **Open Reminders**.

**Example**: the toolbar icon shows 1. Press `g` then `n`: the scheduled backup failed because the disk is full. Free some space and press `Enter` on **Retry**; the row goes away.
