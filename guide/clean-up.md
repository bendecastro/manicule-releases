# Clean up

Back to the [guide](README.md).

## Delete and restore
<!-- guide: commands item.delete bookmark.delete trash.restoreBookmark trash.restoreBookmarksInto item.restoreTo trash.listStacks trash.restoreStack goTo.trash trash.empty trash.previewPurge trash.purge; places Trash -->

Deleting a bookmark removes it from the browser. Its tags and note wait in **Trash**, in case you want it back. Deleting a folder deletes everything in it.

**Keys**: `d` deletes the bookmark or folder you are on, or everything selected. `g` then `t` goes to Trash. In Trash, `r` restores a page to where it was. To restore into another folder, cut it with `x`, go to that folder and paste with `p`.

**Mouse**: click the delete button on a row, or right-click it and choose **Delete**. In Trash, use a row's **Restore** or **Restore to…**.

**Example**: you delete an old recipe and regret it a week later. Press `g` `t`, find it, and press `r`. It is back in its folder with its tags and note.

Nothing leaves Trash on its own. Saving the same page again brings back its old tags and note.

Use **Restore** on a forgotten stack to bring back its folders and remaining bookmarks. This works only in the browser that forgot it, even after its Undo is no longer available in Activity. Bookmarks you already restored or deleted for good are not copied again.

To delete for good, press `d` on a row in Trash, or use **Empty Trash…** at the top of Trash (or `:` then `empty trash`). Manicule first lists every bookmark or stack it would delete, with the count, and deletes only that list once you confirm. Bookmarks deleted for good leave the Trash on every computer and cannot be restored. If the Trash changed in the meantime, for example another computer brought a bookmark back, nothing is deleted and the list is shown again.

## Undo a change
<!-- guide: commands undo redo changeset.undo -->

Almost every change in Manicule can be taken back: a delete, a move, a tag, a snooze. After each change, a bar at the bottom says what happened and offers Undo.

**Keys**: `u` (or `Ctrl+Z`) undoes your last change, in any Manicule page or tab; press it again to go one more change back. `U` (or `Ctrl+Shift+Z`, and `Ctrl+Y` outside macOS) redoes what you undid. A new change of yours ends what can be redone. Keys typed in a text field are the field's own. Changes made by agents are not undone by these keys.

**Mouse**: click **Undo** in the bar at the bottom.

**Example**: you moved twenty bookmarks into the wrong folder. Press `u`; all twenty go back where they were. Press `U` and they move again.

## See every change in Activity
<!-- guide: commands goTo.activity; places Activity -->

**Activity** lists every change from the last 30 days, newest first: who made it (you, Manicule, or an agent by the name it gave, which Manicule cannot check), what changed and when. Each change has **Undo**, or **Redo** once undone; when neither is possible, the row says why. This is where you undo a change an agent made. In a joined library at compatibility level 3, Activity also shows shared summaries labelled **Another browser**. A shared summary can link to an item when it arrives here, but only the browser that made the change can Undo or Redo it. This includes summaries of automatic changes. Local Undo and Redo work without the helper. A detected profile copy must rejoin and cannot use the original browser’s Undo data. A local change carries a warning until its shared summary has been checked in the library.

To check a change you made here, open **Delivery** or **Note** under it in the full app or side panel. Press `Enter` to open it, `j` to reach **Refresh** or the suggested action, and `Esc` to close it. Opening the list only reads the result. The shared Activity summary travels separately. Its arrival alone doesn’t confirm the edit.

For automatic changes, settings and changes no longer in Activity, open **Settings › Library › Recent changes**. Choose the change by its time and what changed. A change can have several parts, such as a note and tags. Each has its own result. A profile confirms the whole change only after verifying all its parts. The last part’s time tells you when it finished.

- **Saved here** means the change was saved in this browser. **Waiting to share** means it is safe here but still queued. **Written to library** means the edit reached the folder.
- **Applied by** names a profile that verified the edit and gives its verification time. Match the ID with **Settings › Library › This profile’s delivery ID** there, not the contribution ID in Privacy. The last successful check is when this browser checked the library.
- **Not confirmed** means there is no confirmation yet, even if the other profile is online. **Refresh** checks again. If a check fails, earlier results are **Historical**. Use **Retry** or follow the review button to resolve the hold.
- **Superseded** means a newer change replaced that part. **No longer tracked** means the evidence expired or was removed. **Unknown** means Manicule cannot identify the result with certainty.

If you wiped a browser profile, Manicule can’t tell whether it’s gone or just quiet. In **Settings › Library › Other profiles**, check the delivery ID and when it was last seen. Choose **Forget this profile**, then **Forget** (`Enter` to confirm, `Esc` to cancel). This stops waiting for that ID in this browser profile only. It doesn’t delete anything or disconnect another browser. Repeat in each profile that still lists the old ID. If the profile sends new evidence it can appear again, but its old confirmations stay historical.

When an agent asks for a large or destructive change, it waits at the top of Activity as a plan. **Discard** cancels it, so the agent cannot apply it. A plan that needs your click (by default, changes that cannot be undone, such as emptying the trash; Settings, Agents, **Require a click in Manicule** picks which) also has **Apply**: it runs only when you click it. The number beside Activity in the sidebar counts the plans waiting.

**Keys**: open the launcher, type "activity" and choose **Go to Activity**. There, `j` and `k` move between the buttons and `Enter` presses one.

**Mouse**: click **Activity** in the sidebar, just above Trash.

## Remove duplicates
<!-- guide: commands goTo.duplicates duplicates.preview duplicates.apply; places Duplicates -->

Open **Duplicates** under **Tidy up**, or type `duplicates` in the launcher. Each copy shows its own folder, date added and details. Sort by **Largest group**, **Folder** or **Date added** (`s` focuses the control). Press `d` on a copy or click **Remove** to send just that copy to Trash.

1. Click **Clean up** to see which copies would go to Trash. The safe pile proposes a keeper for copies in one folder or where at most one copy carries anything of its own.
2. In **Review**, choose one keeper per group you want to clean up. Groups you skip are left alone. Leave carry-over on to add tags, notes, Favorite and Read later to the keeper, or turn it off to leave the keeper's fields alone.
3. Click **Confirm**. Every removed copy keeps its own data in Trash. **Undo** on the result or in Activity takes back the whole clean-up in one step if it is still safe to undo.

## Find broken links
<!-- guide: commands goTo.broken linkCheck.start linkCheck.cancel linkCheck.recheck linkCheck.recheckProgress linkCheck.cancelRecheck item.recheck item.useFinalAddress; places Broken links -->

**Broken links** checks whether your bookmarked pages still work, and lists the ones that are broken, unreachable or too slow to answer. **Page gone** lists broken or unreachable pages. **Could not check** lists pages that took too long to answer; they may still work. Each row shows the last result and when it was checked. The check also finds a picture for bookmarks that have none.

Use **Sort** to order each group by **Check date** (newest first), **Site**, or **Folder**. Press `s` to focus Sort and `Enter` to open it.

To check, Manicule needs access to all sites. It explains why and asks only when you click. If you say no, nothing else changes. The check visits each page without your logins, a few at a time, and skips addresses on your own network. It does not follow a page that moved, so a moved page is not counted as broken.

Use **Recheck** in a row’s menu (Shift+F10 or right-click), or select rows and choose **Recheck** in the bulk bar. Only the chosen addresses are checked. While Recheck runs, rows keep their last result until a new one is stored; they may move to another group or leave the list. Use **Cancel Recheck** to stop. Recheck does not edit your bookmarks and has no Undo.

**Keys**: open Broken links from the launcher (`:` then `broken`). Select the broken bookmarks with the usual keys and delete or move them.

**Mouse**: click **Broken links** in the sidebar, then **Allow access to all sites** the first time. The check can be cancelled and resumed later.

**Example**: after a few years, some of your saved shops have closed. Run the check, select everything it lists with `Ctrl+A`, and press `d`.

## Settle sync conflicts
<!-- guide: commands goTo.conflicts syncConflict.answer; places Sync conflicts -->

**Sync conflicts** lists the changes Manicule will not settle on its own while it keeps this browser and your library alike: a bookmark file changed by hand (every hand edit waits here; none is taken in until you answer), a bookmark you changed in this browser while the library changed it too, folders that appeared while Manicule was closed, and two bookmarks it cannot tell apart. Each row says what happened, shows both values, and has one button per answer, such as **Keep this browser's title** or **Keep the library's title**. It shows in the sidebar only while it lists something.

**Keys**: open it from the launcher (`:` then `conflicts`). Move with `j` and `k` and press `Enter` on a button.

**Mouse**: click **Sync conflicts** in the sidebar, then the button for the answer you want.

**Example**: you renamed a bookmark here while another computer renamed it too. The row shows both titles; click the one to keep, and every computer gets it.

## Confirm changes before they are made
<!-- guide: commands goTo.mirrorPreview mirrorPreview.answer -->

**Changes to confirm** is the preview Manicule shows before it makes a change you may not expect: a large change, such as deleting more than 25 bookmarks at once, and bookmarks changed or added in this browser while Manicule was not running. A large change says how many bookmarks it touches, in which folders, and whether it goes into the library or into this browser; it waits until you click **Confirm**. A change found at start shows this browser's value beside the library's, with one button for each. If anything changed since the preview was shown, nothing is written and the preview shows the change again.

**Keys**: open it from the launcher (`:` then `confirm`), or press `Enter` on its entry in **Needs attention**.

**Mouse**: click **Open the preview** on its entry in **Needs attention**, then the button for the answer you want.

**Example**: you deleted a folder of 40 bookmarks in this browser. Manicule waits; the preview says it will delete 40 bookmarks from the library. Click **Confirm** and every computer gets the change.

## See what needs attention
<!-- guide: commands goTo.needsAttention attention.dismiss; places Needs attention -->

**Needs attention** lists trouble Manicule cannot fix on its own: a helper that needs an update or does not answer, a scheduled backup that failed, stored data the browser may clear or has cleared, and bookmarks that are due. Each row says what happened and has one button to fix it. It shows first in the sidebar, with its count, only while there is something in it, and an entry leaves by itself once the trouble is fixed. The count of trouble entries (not bookmarks due) also shows on Manicule's toolbar icon.

**Keys**: `g` then `n` opens it. Move with `j` and `k` and press `Enter` to run the row's button. To hide a row you cannot fix now, press `d` on it (or click its **Dismiss** button, or choose **Dismiss** in the launcher); it comes back if the trouble changes (for example, a backup fails again). Some rows, such as lost stored data, cannot be dismissed.

The separate [Continue](get-around.md#continue-from-another-browser) suggestion uses **Dismiss Continue** in the launcher, not `d`.

**Mouse**: click **Needs attention** in the sidebar, then the button on a row: **Update**, **Retry**, **Open Settings** or **Open Reminders**.

**Example**: the toolbar icon shows 1. Press `g` then `n`: the scheduled backup failed because the disk is full. Free some space and press `Enter` on **Retry**; the row goes away.
