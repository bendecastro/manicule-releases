# Group tabs into a stack

Back to the [guide](README.md).

## Make a stack
<!-- guide: commands stack.new stack.saveList stack.saveWindow stack.undoList -->

A stack is a list of pages for one task, such as a trip or a purchase. It doesn’t move bookmarks into a folder. You can make one from the tabs you have open, and later open all of it again as a tab group. Stacks are listed in the places panel, below Remembered, while you work on them.

Saving leaves your tabs open. To close them together, close the window, or close the tab group from its own menu. A stack keeps links, not text typed into a page. When you save a window or tab group as a new stack, the result tells you how long it can go unused before it moves to Trash.

**Keys**: press `A` (Shift and `a`), then `w` for This window, `g` for A tab group, `s` for The selection, or `e` for Empty. If asked, choose the tab group first. Then type a name. You can also set a browser-wide shortcut for **Save window as stack** (see [Keys](keys.md#global-shortcuts)). `u` takes a new stack back.

**Mouse**: select bookmarks, open **⋯** (More) in the bar above the list and choose **New stack…**. To list the pages directly in a folder, right-click it in the places panel and choose **New stack from this folder**.

**Example**: you have eight tabs open about a trip to Lisbon. Press `A`, then `w`, type `Lisbon`, and press `Enter`. Lisbon shows under Stacks in the places panel. It lists existing pages and remembers new ones without moving any bookmarks.

Opening tabs needs the browser's permission to read your tabs; Manicule asks the first time. If you say no, only The selection and Empty are offered.

## Add pages or update a stack
<!-- guide: commands stack.addTo stack.previewUpdate -->

Select pages, or focus one in the list, and press `Y` (Shift and `y`) or choose **Add to stack…**. Pick a stack. Pages already in it are skipped. In the toolbar popup, type `stack` and choose **Add to stack…** for the current page; the app’s launcher also offers the current tab. An unsaved page is remembered, not bookmarked.

To refresh a stack from a window or tab group, type the existing stack’s name when saving. **Update** shows what will be added and removed before replacing the list. You can save a separate stack instead, or cancel. The notice offers **Undo**. Removed pages stay in the library.

A page’s **Stacks** line in Details links to each stack it appears in. To take it out of one, open that stack and press `d` on the page, or choose Remove from stack in its row menu.

## Continue with a stack

After you open a stack or one of its pages in another joined browser, **Continue** can offer that stack here. Choose it to see the list in a new Manicule tab. It doesn’t open the pages or replace the tabs you’re using.

**Dismiss** hides this suggestion in this browser profile only. The stack stays where it is. Using it again in the other browser can bring back the suggestion. [Continue can also return you to an article](read-it-later.md#continue-from-another-browser).

## When a stack waits on one browser

A stack that is not shared yet may say why under its heading, after about five minutes. A stack without a note may still be missing on your other computers: open Manicule there to check. If the note names a file, let the library folder finish syncing, then move the file out and keep it. That deletes nothing in Manicule.

## Open, put away or delete a stack
<!-- guide: commands goTo.stacks stack.open stack.useList stack.changeList stack.removeMember item.deleteFromLibrary stack.expire stack.putAwayOrTakeOut stack.rename stack.keepOrForget stack.delete; places Stacks, Put away -->

**Stacks** in the places panel lists your stacks, A to Z. A stack you are done with for now can be put away: it leaves the list but stays searchable, in a folded **Put away** list below. The count shows how many pages are live. The list shows each page in stack order and names its folder or **Remembered**. Use `is:stack` to find stacks or `is:putaway` for just the ones put away.

On New Tab or in the toolbar popup, type a stack’s name and choose **Go to ‹name›** to see its list, even if you put it away. Type `tabs` for **Go to Stacks** while a stack is out.

![A stack open in the full app, with Keep beside the deadline](images/stack.png)

Inside a stack, `d` removes the page from that list. Undo puts it back. Use **Delete from library** if you want to delete the page itself.

**Keys**: `g` then `s` goes to the first stack. On a stack, `o` opens all its live pages in a new tab group, and `w` puts it away or takes it out again.

**Mouse**: open a stack and use **Open stack** or **Put away** beside its heading. In the places panel, right-click a stack for a menu that also offers **Rename** and **Delete stack**. Deleting a stack sends the list to Trash and leaves its pages alone.

A stack saved from tabs starts a forgetting clock. Its row and heading show the deadline, even when it is in **Put away**. Opening or working on the stack moves its deadline. **Keep**, beside the deadline or in the launcher, turns forgetting off for that stack, and the button goes with the deadline. To turn forgetting on again, choose it in the stack's menu, where a tick means the stack is not forgotten. A stack made from a selection, an empty stack or a folder starts without a clock; choose it there to start one. **Settings → Saving and keeping** sets the interval (30 days by default).

When the deadline passes, Manicule sends the stack to **Trash**. Only the list goes to Trash, not its pages. Use **Undo forgetting** in Activity or **Restore** in Trash on the browser that forgot it.

**Example**: back from Lisbon, choose **Keep**, then press `w` on the Lisbon stack. It moves into Put away. Next year, search for `Lisbon`, or unfold Put away and press `w` again to take it out.

The group hides when you have no stacks.
