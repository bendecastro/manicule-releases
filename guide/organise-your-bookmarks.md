# Organise your bookmarks

Back to the [guide](README.md).

## Collections and folders
<!-- guide: commands goTo.all collection.fold folder.new collection.create item.rename bookmark.rename collection.rename; places All bookmarks, Collections, Mobile bookmarks -->

Collections are your browser's bookmark folders: Bookmarks bar, Other bookmarks and the folders inside them. They are the same folders you see in the browser's bookmark manager. **Mobile bookmarks** shows too when your phone has saved bookmarks. **All bookmarks**, near the top of the places panel, lists every bookmark from every folder, the ones you use most first.

**Keys**: `g` then `a` goes to All bookmarks. In the places panel, `Space` folds or unfolds a collection. `a` makes a new folder. `F2` renames the bookmark or folder you are on; on a folder, `e` renames it too.

**Mouse**: open **Places** and click a collection to see what is in it. Click its arrow to fold or unfold it. Click **⋯** beside the list's title and choose **New folder**, or right-click a folder and choose **New folder inside**. Right-click a row and choose **Rename** to rename it.

**Example**: press `a`, type `Holidays`, and press `Enter`. A new Holidays folder appears after the row you were on.

## Favorites
<!-- guide: commands item.favorite goTo.favorites; places Favorites -->

Mark the bookmarks you care about most as favorites. **Favorites**, first under Smart collections, lists them all.

**Keys**: `f` marks the bookmark you are on as a favorite, or takes the mark off. With several selected, it marks all of them. `g` then `f` goes to Favorites.

**Mouse**: point at a bookmark's row and click **Favorite**, or right-click it and choose **Favorite**.

**Example**: press `f` on your bank's login page. It now shows in Favorites.

## Tags
<!-- guide: commands item.tag item.tagFromChat tag.rename tag.delete place.renameTag place.deleteTag sidecar.edit; places Tags -->

Tags are labels you add to bookmarks. A bookmark can have many tags, and a tag can be on bookmarks in any folder. **Tags**, near the bottom of the places panel, opens to a list of every tag; click one to see its bookmarks.

**Keys**: `t` opens the bookmark's tags field. With several selected, `t` opens a tag picker that adds or removes a tag on all of them. On a tag in the places panel, press `Shift+F10` or the Menu key for **Rename tag** or **Delete tag**.

**Mouse**: click Tags in a bookmark's details. With several selected, click **Tags** in the bar above the list. Click a tag’s × and type its replacement. The old tag stays crossed out until you save. To rename or delete a tag everywhere, right-click it in the places panel or open it and use **⋯** beside the list's heading.

If the name belongs to another tag, **Rename** becomes **Merge** and one **Undo** separates the tags again.

**Tags from an AI chat…**: select up to 50 bookmarks and choose this command in **More** or the Launcher. **Copy for the chat** copies their titles, addresses and tags, plus your most used tags. Nothing is sent until you paste that text into a chat; the company behind the chat then has it, so use one you trust. Paste the chat’s reply back into the dialog. Untick any bookmarks you want to leave alone and choose **Add tags**. This only adds tags. One **Undo** in Activity takes them all back. You do not need the helper.

**Example**: select five bookmarks about Italy, press `t`, type `italy`, and press `Enter` to add the chip. Press `Enter` again with the field empty to save the tag on all five. Those still in the list stay selected, so `m` moves them together.

Renaming or deleting a tag changes every bookmark that has it, and can be undone with `u`.

## Move bookmarks to a folder
<!-- guide: commands item.moveTo item.moveToNumber folderNumber.set goTo.unsorted bookmark.move -->

Move to puts the bookmarks you choose at the end of the chosen folder. Give the folders you use most a number from `1` to `9`, and you can move to them, or go to them, with one more key. `0` is always **Unsorted**.

**Keys**: `m` opens Move to; type part of a folder's name and press `Enter`. `m` then a digit moves straight to that numbered folder. `g` then a digit goes to it. To give the folder you are looking at a number, press `=` then the digit.

**Mouse**: right-click a row and choose **Move to…**, or select several and click **Move to…** in the bar above the list, then click the folder. Set folder numbers in Settings, **Folder numbers**, or hold `Alt` and press a digit on a folder in Move to.

**Example**: open your Recipes folder and press `=` then `3`. From then on, `m` `3` files the bookmark you are on into Recipes, and `g` `3` takes you there.

## Cut, copy and paste
<!-- guide: commands item.cut item.paste item.copy bookmark.pasteLinks -->

Cut and paste moves bookmarks and folders to an exact place in a folder. Copy puts a bookmark's address on the clipboard.

**Keys**: `x` (or `Ctrl+X`) cuts; cut rows have a bar on the left and say "Cut" until you paste or press `Esc`. Go to the row you want them after and press `p` (or `Ctrl+V`). `y` (or `Ctrl+C`) copies the address; with several selected, it copies them as a list of links. If you copied web addresses somewhere else, `p` saves them as new bookmarks.

**Mouse**: right-click a row and choose **Cut**, **Paste** or **Copy link**.

**Example**: copy three addresses from an email, one per line. In Manicule, go to your Reading folder and press `p`. Three new bookmarks appear.

## Change the order
<!-- guide: commands item.reorder item.reorderArrows bookmark.reorder sort.list folder.sortByName collection.sortByName -->

Each list can be shown in a different order, and a folder keeps your own order (Manual) too.

**Keys**: `J` and `K` (or `Alt+↓` and `Alt+↑`) move the bookmark you are on one place down or up. `s` then a letter sorts the list: `m` Manual, `d` Date added, `n` Name, `b` Best, `u` Due date, `r` Reading time, `q` Queue order, `p` Reading position (most recently saved place first). Manicule remembers each list’s order on this computer; a smart collection’s order travels with it to your other computers.

**Mouse**: click **⋯** beside the list's title and choose an order under **Sort**. Right-click a row for **Move up one place** and **Move down one place**. To sort a folder by name for good, open the launcher and choose **Sort folder by name**: folders come first, then bookmarks, A to Z, and the browser's own order changes too.

**Example**: press `s` then `n` to see a long folder A to Z. Press `s` then `m` to go back to your own order.

## Act on many bookmarks at once
<!-- guide: commands item.select selection.run selection.extend selection.all selection.invert selection.open bulk.preview bulk.apply -->

Select several bookmarks, then one key or button acts on all of them: favorite, tag, move, set a reminder, delete, open.

![Three bookmarks selected, with the bar of actions above the list](images/bulk-selection.png)

**Keys**: `Space` selects the row you are on and moves down. `v` starts a run: move with `j` and `k` to extend it, then `v` again to end it. `Shift+↓` and `Shift+↑` extend the selection too, and `Ctrl+A` selects everything in the list. `o` opens every selected bookmark in background tabs. `Esc` clears the selection.

**Mouse**: point at a row and tick its box, or Shift-click to select a range. To select everything, click **⋯** beside the list's title and choose **Select all**. The bar above the list then offers what suits the place, such as **Favorite**, **Tags**, **Move to…** and **Delete** in a folder. **⋯** (More) has the rest, such as **Open all** and **Set reminder…**. **Clear** clears the selection. **Invert selection** is in the launcher.

**Example**: in Unsorted, select the six bookmarks about your new job with `Space`, press `m`, type `work`, and press `Enter`. All six move to Work, and `u` takes the whole move back in one step.

Opening more than 20 bookmarks at once asks first.
