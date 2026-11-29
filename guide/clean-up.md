# Clean up

Back to the [guide](README.md).

## Delete and restore
<!-- guide: commands item.delete bookmark.delete trash.restore trash.restoreInto trash.purge goTo.trash; places Trash -->

Deleting a bookmark removes it from the browser. Its tags and note wait in **Trash** for 30 days, in case you want it back. Deleting a folder deletes everything in it.

**Keys**: `d` deletes the bookmark or folder you are on, or everything selected. `g` then `t` goes to Trash. In Trash, `r` restores a page to where it was. To restore into another folder, cut it with `x`, go to that folder and paste with `p`.

**Mouse**: click the delete button on a row, or right-click it and choose **Delete**. In Trash, use a row's **Restore** or **Restore to…**.

**Example**: you delete an old recipe and regret it a week later. Press `g` `t`, find it, and press `r`. It is back in its folder with its tags and note.

Pages are removed from Trash for good after 30 days. Saving the same page again before then brings back its old tags and note.

## Undo a change
<!-- guide: commands undo redo changeset.undo -->

Almost every change in Manicule can be taken back: a delete, a move, a tag, a snooze. After each change, a bar at the bottom says what happened and offers Undo.

**Keys**: `u` (or `Ctrl+Z`) undoes your last change, in any Manicule page or tab; press it again to go one more change back. `U` (or `Ctrl+Shift+Z`, and `Ctrl+Y` outside macOS) redoes what you undid. A new change of yours ends what can be redone. Keys typed in a text field are the field's own. Changes made by agents are not undone by these keys.

**Mouse**: click **Undo** in the bar at the bottom.

**Example**: you moved twenty bookmarks into the wrong folder. Press `u`; all twenty go back where they were. Press `U` and they move again.

## Remove duplicates
<!-- guide: commands goTo.duplicates; places Duplicates -->

**Duplicates** lists pages you saved more than once, with the folder each copy is in. They share one set of tags and one note.

**Keys**: open it from the launcher (`:` then `duplicates`). On a copy you do not need, `d` deletes that copy; the tags and note stay with the others.

**Mouse**: click **Duplicates** in the sidebar, then the delete button on the extra copy.

**Example**: the same news site is in Bookmarks bar and in Unsorted. In Duplicates, delete the one in Unsorted.

## Find broken links
<!-- guide: commands goTo.broken linkCheck.start linkCheck.cancel; places Broken links -->

**Broken links** checks whether your bookmarked pages still work, and lists the ones that are broken, unreachable or too slow to answer. It also finds a picture for bookmarks that have none.

To check, Manicule needs access to all sites. It explains why and asks only when you click. If you say no, nothing else changes. The check visits each page without your logins, a few at a time, and skips addresses on your own network. It does not follow a page that moved, so a moved page is not counted as broken.

**Keys**: open it from the launcher (`:` then `broken`). Select the broken bookmarks with the usual keys and delete or move them.

**Mouse**: click **Broken links** in the sidebar, then **Allow access to all sites** the first time. The check can be cancelled and resumed later.

**Example**: after a few years, some of your saved shops have closed. Run the check, select everything it lists with `Ctrl+A`, and press `d`.

## Settle sync conflicts
<!-- guide: commands goTo.conflicts conflict.choose syncConflict.open; places Sync conflicts -->

If you keep your bookmarks in Markdown files and sync them with Syncthing (see [Markdown files and the helper](markdown-files-and-the-helper.md)), two computers sometimes change the same file at once. Syncthing then keeps both versions. **Sync conflicts** shows in the sidebar while there are any.

**Keys**: open it from the launcher (`:` then `conflicts`). Move to a conflict with `j` and `k` and press `Enter` to see both versions side by side; `Esc` closes them.

**Mouse**: click **Sync conflicts** in the sidebar, click **Open** on a conflict, and click **Keep this version** on the one you want.

**Example**: you edited a note on two computers on the same evening. In Sync conflicts, compare the two notes and keep the longer one.

You can undo your choice. Manicule never deletes Syncthing's extra copy; delete it yourself once you have chosen. Only Syncthing's conflict copies are recognised.

## See what needs attention
<!-- guide: commands goTo.needsAttention attention.dismiss; places Needs attention -->

**Needs attention** lists trouble Manicule cannot fix on its own: a helper that needs an update or does not answer, a Markdown save or a scheduled backup that failed, sync conflicts waiting, stored data the browser may clear or has cleared, and bookmarks that are due. Each row says what happened and has one button to fix it. It shows first in the sidebar, with its count, only while there is something in it, and an entry leaves by itself once the trouble is fixed. The count of trouble entries (not bookmarks due) also shows on Manicule's toolbar icon.

**Keys**: `g` then `n` opens it. Move with `j` and `k` and press `Enter` to run the row's button. To hide a row you cannot fix now, open the launcher (`:`) on it and choose **Dismiss**; it comes back if the trouble changes (for example, a backup fails again). Some rows, such as lost stored data, cannot be dismissed.

**Mouse**: click **Needs attention** in the sidebar, then the button on a row: **Update**, **Retry**, **Open Settings**, **Open Sync conflicts** or **Open Due**.

**Example**: the toolbar icon shows 1. Press `g` then `n`: the Markdown save failed because the disk is full. Free some space and press `Enter` on **Retry**; the row goes away.
