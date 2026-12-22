# Find anything

Back to the [guide](README.md).

## Search your bookmarks
<!-- guide: commands goTo.search usage.open usage.read -->

The search box looks through every bookmark's title, address, tags and note, in every folder. While a search is on, it shows as its own entry at the top of the sidebar. Going to another place clears the search. When nothing matches a search of plain words, a **Search the web** button opens the launcher with your words, ready to send to a website. Results show the first line of each bookmark's note, so two pages with the same title can be told apart.

![A search for bookmarks tagged cooking that mention bread, with the filter buttons under the search box](images/search.png)

Results come in the order Manicule calls **Best**: the closest matches first, then the ones you open most. Manicule learns from the bookmarks you open and the words you picked them with. All of this stays on your computer.

**Keys**: `/` puts the cursor in the search box. `↓` moves into the results and `Enter` opens one. `Esc` clears the search. On a result, `g` then `w` shows it in its own folder.

**Mouse**: click the search box above the list and type. The buttons under the box (Favorites, Tag, Type, Created, Folder, Untagged, More) add a filter without typing.

**Example**: press `/` and type `pasta #recipe`. You see only bookmarks with the tag `recipe` that mention pasta.

**Edit a filter**: click its chip and choose **Edit as text**. To edit the last chip with the keyboard, put the cursor at the start of the text after it and press `Backspace`. The chip turns back into text, with the cursor just after it. A phrase before the chip comes back too, including its quotes and any minus sign. For example, in `#a -"web dev" #b grid`, press `Backspace` just before `grid`. The `#a` chip stays in place and the cursor lands just after `#b`.

Use these words to narrow a search. Filters such as `#tag` become chips when you press `Space`. Quoted phrases stay in quotes.

| Type | Finds |
| --- | --- |
| `#tag` | bookmarks with this tag; `#"reading list"` for a tag with spaces |
| `-word` | bookmarks without this word |
| `"a phrase"` | this exact phrase |
| `title:`, `note:`, `link:` | the word in the title, the note or the address only |
| `site:nytimes.com` | pages on this site |
| `in:Work` | bookmarks in a folder called Work or its subfolders; `in:3` for folder number 3 |
| `type:article`, `type:video`, `type:image`, `type:link` | bookmarks of this type |
| `is:favorite` | favorites |
| `is:due`, `is:snoozed`, `due:today` | due now, due on a later day, due today |
| `is:later`, `is:upnext`, `is:dropped`, `is:read` | in the reading queue, in Up next, dropped from the queue, read |
| `length:<10m` | pages you can read in under 10 minutes |
| `is:reading` | unfinished articles in bookmarks and remembered pages, as in [Continue reading](read-it-later.md#pick-up-an-unfinished-article) |
| `is:remembered` | remembered pages instead of bookmarks |
| `is:stack`, `is:putaway` | stacks; stacks that are put away |
| `is:broken`, `is:duplicate` | broken links; pages saved more than once |
| `has:note`, `has:tag`, `has:cover`, `notag:true` | with a note, with a tag, with a picture, with no tags |
| `created:2024-05`, `created:<30d` | added in May 2024; added in the last 30 days |
| `updated:`, `opened:`, `read:` | changed, last opened, or read on a date, written like `created:` |
| `match:OR` | any of the words instead of all of them |

`opened:` needs access to your browser history (Settings, Privacy).

## Use the launcher
<!-- guide: commands palette.open; places Commands, Open tabs, History, Search with… -->

The launcher is one box that finds bookmarks, open tabs and pages from your history, sends a search to a website, and runs any of Manicule's actions by name. Use it when you do not remember a key.

**Keys**: `:` opens it in the full app and the side panel. Type a few words; the rows are grouped into **Commands**, **Bookmarks**, **Remembered**, **Open tabs**, **History** and **Search with…**. `↑` and `↓` move, `Tab` jumps to the next group, `Enter` runs the row, `Esc` closes. The first row, "Search bookmarks for …", moves what you typed into the main search.

In the full app and on New Tab, website chips wrap to leave room to type. In a narrow New Tab window, **Open Manicule** moves below the launcher.

In the full app, `Shift+Tab` jumps back one group, and `Alt+G` (`Control+Option+G` on Mac) opens help for the selected command. The toolbar popup shows your browser’s assigned shortcuts beside the commands they run.

**Mouse**: click **Commands** in the sidebar. In the toolbar popup the launcher is already open; you can also right-click Manicule's icon and choose **Open launcher**.

**Example**: you want to sort a folder by name for good but do not know a key for it. Press `:`, type `sort folder`, and press `Enter` on **Sort folder by name**.

Open tabs need the browser's permission to read your tabs, and History needs access to your history. The launcher asks when you first use them.

## Search a website from the launcher
<!-- guide: commands searchProvider.add searchProvider.update searchProvider.delete searchProvider.import searchProviderGroup.add searchProviderGroup.update searchProviderGroup.delete -->

The launcher can send what you type to a website's own search, such as YouTube, Wikipedia or Amazon. Each website has a short trigger word. Until you choose a website, nothing you type leaves your computer.

**Keys**: in the launcher, type a trigger and a space, such as `yt ` for YouTube, or `!yt`. A chip shows the website; the rest of what you type goes to it. `Backspace` in an empty box removes the chip.

Type `gp` then `Space` for Grokipedia, or `gpt` then `Space` for ChatGPT. You can also use `!gp` for Grokipedia and `!gpt` or `!chatgpt` for ChatGPT. For `!grok`, first open **Search providers** in Settings, expand **providers switched off** and turn on Grok. Turn on **Button** too if you want to click it in the launcher.

If another website or group already uses one of these new triggers, it keeps it while active. If you already search Grokipedia or Grok through a website you added or edited, the built-in version stays off while yours is on.

**Your default search engine**: type `?` first in the launcher. A chip shows your default search engine, and the rest of what you type goes to it. `?` searches with your default search engine, the one your browser uses for its address bar. `Backspace` in an empty box removes the chip.

**Mouse**: click a website's button in the launcher. To add, change or turn off websites, open Settings, **Search providers**. You can also make a group that searches several websites at once.

**Example**: press `:`, type `yt bread starter`, and press `Enter`. YouTube opens in a new tab with the results for "bread starter". Type `?bread starter` instead to search with your default search engine.

## Save a search as a smart collection
<!-- guide: commands search.save smartCollection.save smartCollection.rename smartCollection.update smartCollection.sort smartCollection.reorder smartCollection.resetToDefault smartCollection.delete smartCollection.undo smartCollection.reset smartCollection.restore place.renameSmartCollection place.deleteSmartCollection smartCollection.move; places Smart collections -->

A smart collection is a saved search with a name. It sits in the sidebar under **Smart collections** and shows every bookmark that matches, including ones you save later. It is not a folder: a bookmark can be in many smart collections at once. Manicule starts you with a few, such as Recently added, Untagged, Videos and Quick reads. Look for the hourglass next to **Quick reads**: it shows pages in Read later that take less than ten minutes. The clock marks **Last opened** and browser history.

**Keys**: with the search box focused, `Ctrl+S` saves the search as a smart collection. In the sidebar, `J` and `K` move a smart collection down or up. `u` takes back any change.

**Mouse**: while searching, open the **⋯** menu beside the list's heading and choose **Save as smart collection**. On a smart collection, the same menu has **Rename**, **Delete**, and **Reset to default** for one Manicule made that you changed. If you change a smart collection's search, the box offers **Update** or **Save as new**. In the launcher, **Restore default smart collection** brings back one you deleted.

**Example**: you often look for short articles. Search `type:article length:<10m`, press `Ctrl+S`, and name it `Short reads`. It is now in the sidebar, and new short articles show up in it on their own.

## Start from New Tab
<!-- guide: places Frequently used, Bookmarks -->

Manicule is your New Tab page. A new tab shows what is due and what to read next, then **Frequently used** (the nine bookmarks you open most), **Recent** and **Favorites**. Its box is the launcher: typing finds bookmarks, remembered pages, open tabs, history and commands, and a trigger such as `yt` searches that site. `Enter` opens the top bookmark, or searches the web when nothing matches.

**Keys**: with the box empty, `1` to `9` open the frequently used bookmark in that slot. Start typing to search, or press `/` or `Space` first to search for a number. Arrow keys move between rows and `Enter` opens one. `Esc` clears the box.

**Mouse**: click any row. Type in the box to search.

**Example**: open a new tab and press `1` to go straight to the site you use most.

To keep the browser's own New Tab instead, turn off **Use Manicule as New Tab** in Settings, General. While Manicule is the New Tab, the browser adds a bar at the bottom of the page; to hide it, right-click it and choose "Hide footer on New Tab page".
