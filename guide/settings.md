# Settings

Back to the [guide](README.md).

## Open Settings
<!-- guide: commands goTo.settings library.previewJoin library.join library.resumeMirror library.themeCutover; places Settings -->

Settings holds the choices that apply everywhere in Manicule. If Settings is already open in a tab, Manicule brings that tab forward instead of opening another.

![Settings, open at General](images/settings.png)

**Keys**: `g` then `,` opens Settings. In the launcher, type `settings` and a group's name, for example "Settings: Backup", to go straight to it.

**Mouse**: click **Settings** at the bottom of the sidebar, or in the toolbar popup.

**Example**: press `g` `,`, then type `theme` in **Filter settings** at the top to find the theme setting.

Settings is in groups:

- **General**: the default save folder, the theme (light or dark, and colour schemes such as Catppuccin Mocha and Tokyo Night, or your own), Manicule as New Tab, the key strip, column widths.
- **Folder numbers**: which folder has which number.
- **Browser shortcuts**: the global shortcuts, why one has no key, the open-tabs permission Save window as stack needs, and a link to change them (see [Keys](keys.md#global-shortcuts)).
- **Search providers**: the websites the launcher can search.
- **Copies**: whether to keep page text, and sites to never keep it from.
- **Reading**: how long an unread page stays in the reading queue, an unsaved page kept for Read later or Snooze stays before going to Trash, and an overdue due date stays before it clears.
- **Helper**: see [The helper](markdown-files-and-the-helper.md).
- **Library**: see [Share your library](#share-your-library-with-your-other-browsers) below.
- **Backup**: see [Back up and import](back-up-and-import.md).
- **Privacy**: see below.

## Share your library with your other browsers
<!-- guide: commands library.previewRememberedOffer library.confirmRememberedOffer -->

A library is one copy of your bookmarks, with their folders, tags and notes, kept as files in a library folder on each computer. **Connected** means this browser can reach the library folder on this computer. It does not tell you whether another browser has received your changes. A browser you do not connect keeps its own bookmarks.

It needs [the helper](markdown-files-and-the-helper.md). Every browser you connect needs Chrome's own bookmark sync turned off, or Manicule refuses to connect it. In Chrome: open `chrome://settings/account`, then under **In your Google Account** turn off Bookmarks (in older Chrome: Settings › You and Google › Sync and Google services › Manage what you sync › Customize sync, then turn off Bookmarks, or turn sync off). Keep it off afterwards: while it is on, Manicule pauses and says so.

Your phone is not part of this yet: the bookmarks on your phone and the ones in the library stay separate. With Bookmarks off, your phone no longer gets this computer's bookmarks through Google.

Open **Settings › Library**. If the helper already has a library on this computer, choose **Join your library** to review setup, or **Stay independent** to keep this profile separate. Nothing is shared. To see the invitation again, choose **Change choice** in the same place.

**Keys**: Tab to a button and press Enter. Before joining, press Esc or choose **Cancel** to discard your preview, even while it refreshes. The next preview starts over with current counts.

**Mouse**: if there’s no configured library, click **Set up**. Answer whether your library is already on another computer, then click **Choose folder…** and pick the library folder: an empty one for a new library, or the one your sync app brought.

For either setup, click **Preview the join**. The preview counts the bookmarks that match, those added to this browser, those added to the library and possible duplicates. **Keep both** keeps everything from both sides; **Make this browser match exactly** moves this browser's extra bookmarks to Trash. Click **Join** to connect. Manicule saves a copy of this browser's bookmarks first.

For an existing library, compare the counts here and in the library, including portable settings and lists. Open **Remembered pages** or **Stacks**. Eligible local items start checked. Clear a box with Space to keep that item here, or exclude the whole list. Trash is counted separately. A stack that needs an excluded or unavailable page stays here, even if checked. Include the page or change the bookmark choice to see the counts update. A new stack that uses an excluded page also stays here. To add that page to a shared stack, review the exclusion first. **Join** saves these choices but does not send the selected pages or stacks yet.

**Example**: you use Chrome at work and Helium at home. Set up the helper on both computers and let Syncthing share the library folder. Join from the first browser, which starts the library in the empty folder, then join from the second. Each browser reads changes from its own copy of the folder.

After joining or upgrading, open **Library** and choose **Preview local items**. If the preview cannot open, follow the advice next to the button, then choose **Retry preview**. An empty preview means nothing is ready to share. The preview lists eligible stacks and remembered pages, including items in Trash, but skips exclusions saved at Join. To reconsider those choices, use **Review excluded items** instead. It includes the excluded items alongside the other eligible items. Check the entire list before sharing. A stack shows how many of its remembered pages have yet to be shared. **Share all** offers everything listed to your other browsers. **Keep on this browser** leaves it here and ends the offer. **Cancel** leaves the offer for later. If the preview changes, review it again before sharing.

If the mirror stops, **Library** says why and what to do. When another tool keeps changing the same bookmarks back and forth, Manicule stops mirroring them; stop that tool, then click **Resume the mirror**, and Manicule reads the library folder again and takes in what arrived meanwhile.

When the joined browsers and their helpers support theme sharing, choose **Share this browser’s theme** in **General** on just one browser. The theme choice travels with its imported palette, if any. Light and dark mode and colours from each computer stay local. If an arriving library theme would replace a choice already on this browser, **Theme** explains the pause; choose **Use the library theme** to accept it.

## Privacy and search learning
<!-- guide: commands usage.clear -->

Manicule keeps everything on your computer. It learns which bookmarks you open, to put them first under Best, and it can use your browser history for the same purpose if you allow it.

**Keys**: none; these are in Settings.

**Mouse**: open Settings, **Privacy**. **Browser history** lets Manicule count every visit to a bookmarked page, not just the ones you open from Manicule. **Open tabs** lets the launcher list your tabs. Under **Search learning**, **Clear what search has learned** wipes learning here; other joined profiles still contribute to Best. Use **Forget learning from** to retire a named contribution from shared ranking. Match its ID against the ID shown in **More about this** on that profile.

**Example**: you share your computer and would rather Manicule forgot what you opened. Click **Clear what search has learned**; Best then starts without this profile’s old learning.
