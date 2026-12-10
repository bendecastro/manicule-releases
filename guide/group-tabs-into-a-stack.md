# Group tabs into a stack

Back to the [guide](README.md).

## Make a stack
<!-- guide: commands stack.new stack.create stack.saveWindow stack.mark stack.undo -->

A stack is a folder for one task, such as a trip or a purchase. You can make one from the tabs you have open, and later open all of it again as a tab group. Stacks are listed at the top of the sidebar while you work on them.

**Keys**: press `A` (Shift and `a`), then `w` for This window, `g` for A tab group, `s` for The selection, or `e` for Empty. Then type a name and choose where the folder goes. You can also set a browser-wide shortcut for **Save window as stack** (see [Keys](keys.md#global-shortcuts)). `u` takes a new stack back.

**Mouse**: select bookmarks and click **New stack…** in the bar above the list. To turn a folder you already have into a stack, right-click it and choose **Make stack**.

**Example**: you have eight tabs open about a trip to Lisbon. Press `A`, then `w`, type `Lisbon`, and press `Enter`. The tabs are saved as bookmarks in a new folder named Lisbon, and Lisbon shows under Stacks in the sidebar.

Opening tabs needs the browser's permission to read your tabs; Manicule asks the first time. If you say no, only The selection and Empty are offered.

## Open, put away or stop a stack
<!-- guide: commands goTo.stacks stack.open stack.use stack.keep stack.enableTiming stack.expire stack.putAwayOrTakeOut stack.putAway stack.takeOut stack.unmark stack.chooseFolder; places Stacks, Put away, Missing -->

**Stacks** in the sidebar lists your stacks, A to Z. A stack you are done with for now can be put away: it leaves the list but stays searchable, in a folded **Put away** list below. A stack whose folder was deleted or cannot be found shows in a folded **Missing** list.

![A stack open in the full app, with Open stack and Put away beside its heading](images/stack.png)

**Keys**: `g` then `s` goes to the first stack. On a stack, `o` opens all its bookmarks in a new tab group, and `w` puts it away or takes it out again.

**Mouse**: open a stack and use **Open stack** or **Put away** beside its heading. In the sidebar, a stack's **⋯** menu has **Put away** or **Take out**, and **Stop being a stack**. A folder's own menu has **Stop being a stack** too: the folder and its bookmarks stay, it just stops being a stack.

For a missing stack, click it (or press `Enter`) and answer **Which folder?** to point it at the right folder.

A stack saved from tabs starts a forgetting clock. Its row and heading show the deadline, even when it is in **Put away**. Opening or working on the stack moves its deadline. Choose **Keep** to turn off forgetting for that stack. A stack made from a selection, an empty stack or a marked folder starts without a clock; choose **Enable forgetting** to start one. **Settings → For later** sets the interval (30 days by default).

When the deadline passes, Manicule sends the whole stack to **Trash**. Use **Undo forgetting** in Activity or **Restore** in Trash on the browser that forgot it.

**Example**: back from Lisbon, choose **Keep**, then press `w` on the Lisbon stack. It moves into Put away. Next year, search for `Lisbon`, or unfold Put away and press `w` again to take it out.

The group hides when you have no stacks.
