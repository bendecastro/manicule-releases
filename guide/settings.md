# Settings

Back to the [guide](README.md).

## Open Settings
<!-- guide: commands goTo.settings library.previewJoin library.join library.resumeMirror library.themeCutover; places Settings -->

Settings holds the choices that apply everywhere in Manicule. If Settings is already open in a tab, Manicule brings that tab forward instead of opening another.

![Settings, open at General](images/settings.png)

**Keys**: `g` then `,` opens Settings. In a new tab, **General** has focus. Press `Tab` for **Default save folder**. In the launcher, type `settings` and a group's name, for example "Settings: Backup", to go straight to it.

**Mouse**: click **Settings** at the bottom of the places panel, or in the toolbar popup.

**Example**: open the launcher, type `settings general` and press `Enter`. Settings opens at **General**, where you can choose a **Theme**.

**Preferences** holds the choices about everyday use:

- **General**: the default save folder, the theme (light or dark, and colour schemes such as Catppuccin Mocha and Tokyo Night, or your own palette), and what a new tab opens.
- **Saving and keeping**: whether to keep page text, sites to never keep it from, when unused stacks are forgotten, and when things you set aside, such as unread pages and overdue due dates, are cleaned up.
- **Search providers**: the websites the launcher can search. This browser remembers whether you left **providers switched off** open or closed. **Filter by name or trigger** shows matches either way. Press **Esc** to clear the filter and return to your layout. Point at a website or Tab to it to see **Edit**.
- **Folder numbers**: which folder, stack or smart collection has which number. **Set a number…** adds one. Point at a number or Tab to it to see **Change** and **Clear**.

**Setup** connects Manicule to the rest of your computer:

- **Browser shortcuts**: the global shortcuts, why one has no key, and **Set shortcut** beside each one without a key (see [Keys](keys.md#global-shortcuts)). It also shows when Save window as stack needs permission to read your tabs.
- **Helper**: see [The helper](markdown-files-and-the-helper.md).
- **Library**: see [Share your library](#share-your-library-with-your-other-browsers) below.
- **Agents**: whether AI tools on this computer can reach this browser, the name they see, and which of their changes wait for your click.
- **Backup**: see [Back up and import](back-up-and-import.md).
- **Privacy**: see below.

## Share your library with your other browsers
<!-- guide: commands library.reviewHeldItems library.confirmRememberedOffer -->

To bring in bookmarks from a file, choose **Import bookmarks in Backup** in **Library**. You don’t need the helper.

A library is one copy of your bookmarks, with their folders, tags and notes, kept as files in a library folder on each computer. **Connected** means this browser can reach the library folder on this computer. It does not tell you whether another browser has received your changes. A browser you do not connect keeps its own bookmarks.

It needs [the helper](markdown-files-and-the-helper.md). Every browser you connect needs Chrome's own bookmark sync turned off, or Manicule refuses to connect it. In Chrome: open `chrome://settings/account`, then under **In your Google Account** turn off Bookmarks (in older Chrome: Settings › You and Google › Sync and Google services › Manage what you sync › Customize sync, then turn off Bookmarks, or turn sync off). Keep it off afterwards: while it is on, Manicule pauses and says so.

Your phone is not part of this yet: the bookmarks on your phone and the ones in the library stay separate. With Bookmarks off, your phone no longer gets this computer's bookmarks through Google.

Once the helper is connected, **Needs attention** shows **Library setup** until you choose; its **Open Settings** button brings you here. You can also open **Settings › Library** yourself. If the helper already has a library on this computer, choose **Join your library** to review setup; if not, choose **Set up**. With or without a library on this computer, you can instead choose **Stay independent** to keep this profile separate. Nothing is shared. The line goes when you join or stay independent. To see the offer again, choose **Change choice** in the same place.

**Keys**: Tab to a button and press Enter. Before joining, press Esc or choose **Cancel** to discard your preview, even while it refreshes. The next preview starts over with current counts.

**Mouse**: if there’s no configured library, click **Set up**. Answer whether your library is already on another computer, then click **Choose folder…** and pick the library folder: an empty one for a new library, or the one your sync app brought.

For either setup, click **Preview the join**. The preview counts the bookmarks that match, those added to this browser, those added to the library and possible duplicates. **Keep both** keeps everything from both sides; **Make this browser match exactly** moves this browser's extra bookmarks to Trash. Choose your folder configuration as described below, then click **Join** to connect. For a new library, choose **No, start a new one** and confirm with **Create library** instead. If you’re waiting for a library from another computer, let your sync app finish and choose **Check again**. Manicule saves a copy of this browser's bookmarks first.

For an existing library, compare the counts here and in the library, including portable settings and lists. Open **Remembered pages** or **Stacks**. Eligible local items start checked. Clear a box with Space to keep that item here, or exclude the whole list. Trash is counted separately. A stack that needs an excluded or unavailable page stays here, even if checked. Include the page or change the bookmark choice to see the counts update. A new stack that uses an excluded page also stays here. To add that page to a shared stack, review the exclusion first. **Join** saves these choices. Manicule shares the selected pages and stacks automatically once it can check the library. Items in Trash stay in Trash.

Under **Conflicting preferences**, joining uses the library’s choices. Each line compares this browser with the library. For example, to change the theme afterwards, open **Settings › General › Theme**. That change travels to the other browsers. A choice missing from the library is added once, not every time you start the browser. Permissions stay on this browser.

If setup stops, **Partly joined** tells you what remains. Choose **Retry** in **Settings › Library**. If another browser created the library first or the folder changed, review the new preview. If the folder is missing, unreadable or unset, use **Choose folder…** to select the library folder again. If creation is still unconfirmed, **Start over** checks again and stops this attempt without deleting files. If this browser already created the library, use **Retry** to finish joining. You can still edit your bookmarks. If anything in the preview changed, review the new counts and choices before confirming again.

**Sharing a folder between computers**: we recommend **Syncthing Send & Receive** only between Linux and macOS with all files local, including hidden files, and conflict copies kept (Max Conflicts must not be 0). Choose that setup only if it matches both computers. This describes the folder you picked; it doesn’t change your sync app.

Send Only, Receive Only, Max Conflicts set to 0, unknown modes, untested platforms and other providers are **unverified**. Choose **Other or unknown setup** for any of these. Files may stay online or conflicting edits may be lost.

For the recommended setup, press **Confirm this setup**. For **Other or unknown setup**, read the warning and press **Continue with this unverified configuration**. Do this before creating or joining a library, retrying an interrupted Join or starting a computer check. This applies even to a folder already configured here or a path you typed. Changing the mode or folder, cancelling or opening a new setup requires a fresh choice. You can inspect the preview, wait and choose **Check again** without accepting. A failed safety check still stops you.

The helper runs on Linux and Macs with Apple silicon. Share the entire folder, including the hidden `.manicule` folder, and keep it available locally on both computers. If you already have a library, wait for the files to arrive and choose **Check again**. Don’t create a new library in a folder that’s still downloading. While the folder is editable in setup, use **Choose folder…** in the Library folder row or **Choose another folder** in the preview. Both open the same folder picker and discard the preview, even if you cancel. Once the helper holds a library, you can’t change its folder here. Every browser on this computer shares it.

To test the connection between two computers, use **Check another computer** after both browsers join. No bookmark or note is needed. Anyone with access to the folder can see the test files in `.manicule/checks`, including profile IDs, times and random codes. The check expires 24 hours after the invitation.

1. On the other computer, open **Settings › Library › Another computer**, choose **Check another computer**, then **Ready to check**. Note this profile’s delivery ID.
2. Here, open **Another computer** and choose **Check another computer**. Select that delivery ID, comparing the full ID if needed, then choose **Start check**. Use Tab and Enter or click the buttons.
3. Choose **Check again** on each computer to look for progress. The invited browser replies automatically. Each shows **Last round trip** with the other profile and the time it saw the return. This tests that exchange only, not a particular edit, future delivery or the sync app’s reliability.

If you’re waiting, check both computers’ folder settings and local files. Two profiles using the same helper can’t test each other. Keep all conflict copies if a file can’t be read. **Start over** ends this attempt; use a fresh invitation after expiry. `Esc` or **Cancel** closes the controls without stopping the exchange.

After an upgrade, eligible items share automatically, including items in Trash. Imported or restored stacks and remembered pages stay here. In **Library**, open **Items kept here** and choose **Review imported items** to share them or **Keep on this browser** to leave them out of future reviews. If you left pages or stacks out at Join, **Review excluded items** is there too, to reconsider that choice. Each list includes stacks that depend on the pages shown. Check the list, then choose **Share all** to share everything listed or press Esc to leave it for later. If the list changes or cannot open, check the message and review it again.

If the mirror stops, **Library** says why and what to do. When two browsers keep undoing each other's changes, or a tool keeps changing the same bookmarks back and forth, Manicule stops mirroring those bookmarks; stop the tool, then click **Resume the mirror**, and Manicule reads the library folder again and takes in what arrived meanwhile.

If you see **Library marker conflict**, pause folder sync and stop editing on both computers. Manicule won’t repair files for you.

1. On each computer, copy the **entire** library folder beside the original, outside the share. For example, copy `Library` to `Library-preserved`. Include hidden files and every conflict copy. Don’t use links. Before repairing anything, open **Review recovery** in **Settings › Library** or **Needs attention** on each computer and choose **Check preserved copy**. Leave both originals intact unless both checks pass. Checking a copy doesn’t choose a library or restart sync.
2. Transfer each verified folder intact to the other computer, beside its library, named for that computer’s folder with `-peer` appended (for example `Library-peer`). Keep both preserved folders untouched. On each computer, choose **Copy this computer’s check** and paste it into **Other computer’s check** on the opposite computer. Each check contains the full hash of the library marker (`.manicule/library.md`) and the hash of the preserved copy, not a path or a password. Compare both checks on both screens. The local check survives a restart.
3. Decide together which library to keep. In **both active folders**, restore that same library’s `.manicule/library.md` and `.manicule/settings/settings.md` as a pair. Never mix versions. Reconcile other differences without losing edits. Move competing marker and Settings files out of the active folders, keeping them in the preserved copies. Resume folder sync and wait for both computers to have the same single pair and no new conflict copies.
4. On the computer whose library you kept, choose **Use this library**. On the other, choose **Preview the other library**, check the changes and confirm **Join**. If asked, confirm bookmark sync is off only after checking in the browser. Each computer checks both preserved copies and its current library again. On refusal, keep the copies, correct the problem and retry. A returning conflict pauses sync again.

You can reopen **Review recovery** after sync resumes. **Active work** shows what this browser is still doing. Compare changes set aside at each Join with the selected library, including moves, deletions and theme choices. Opening the review won’t send those changes. Use **Sync conflicts** for changes still waiting for your answer. Press Esc to close the review.

A new library takes its first theme from the browser that creates it. For an older library without a shared theme, choose **Share this browser’s theme** in **Library** or **Needs attention** on just one browser. Both show how many remembered pages and stacks are waiting. The theme choice travels with its imported palette, if any. Light and dark mode and colours from each computer stay local. If you haven’t already confirmed that change in the join preview and an arriving library theme would replace a choice here, **Library** explains the pause; choose **Use the library theme** there to accept it.

## Privacy and search learning
<!-- guide: commands usage.clear -->

Bookmarks are the browser’s own. Manicule keeps tags, notes, remembered pages and saved page text in this browser. A connected library also keeps bookmarks, tags, notes and page text as files in its folder.

Manicule learns which bookmarks you open, to put them first under Best, and it can use your browser history for the same purpose if you allow it. The toolbar popup uses the same counts as New Tab for **Frequently used**. Opening a suggestion counts as a use, not a search choice. Frequent filters get buttons. Manicule counts the kind of filter, not its value. Private windows show learned buttons but no suggestions before typing, and teach nothing. A private tab found by typing can only be switched to, never reopened from a regular window.

**Keys**: none; these are in Settings.

**Mouse**: open Settings, **Privacy**. **Browser history** lets Manicule count every visit to a bookmarked page, not just the ones you open from Manicule. **Open tabs** lets the launcher list your tabs, and **Keep full copy** find the page's tab. **Read open pages** lets **Keep full copy** read that page, and **Downloads** lets **Save as…** write files. Turn one off, and Manicule asks again when a command needs it. Under **Search learning**, **Clear what search has learned** wipes learning here, including filter counts and button choices. Other joined profiles still contribute to Best and can keep a filter button in place. Point at that row or Tab to it to see **Forget learning from**, which retires a named contribution from shared ranking. Match its ID against the ID shown in **More about this** on that profile.

**Example**: you share your computer and would rather Manicule forgot what you opened. Click **Clear what search has learned**; Best then starts without this profile’s old learning.
