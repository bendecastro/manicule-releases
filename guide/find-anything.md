# Find anything

Back to the [guide](README.md).

## Search your bookmarks
<!-- guide: commands goTo.search usage.open usage.read -->

The search box looks through every bookmark's title, address, tags and note, in every folder, and through the page text Manicule keeps (see **Words inside a page** below). Going to another place clears the search. When nothing matches a search of plain words, a **Search the web** button opens the launcher with your words, ready to send to a website. Each result shows its folder, or a matching tag or the part of the note or page text with your word. Move to a result to see its folder and the first line of its note if they aren’t already shown and there’s room. Beside the tags, `+2` means two more tags didn’t fit. Point at the tags to see them all.

![A search for bookmarks tagged cooking that mention bread](images/search.png)

Results come in the order Manicule calls **Best**: the closest matches first, then the ones you open most. Manicule learns from the bookmarks you open and the words you picked them with. All of this stays on your computer.

In the full app and side panel, opening a result won’t move it up while you work through the list. Change the search, choose a sort or visit the place again to use what Manicule learned.

**Keys**: `/` opens the search box above the list. `↓` moves into the results and `Enter` opens one. `Esc` closes suggestions first, then clears the search or restores the saved query in a smart collection. Press `Esc` again to close the box. On a result, `g` then `w` shows it in its own folder.

**Mouse**: open **Places**, click **Search** and type. Type `#` for your tags, or the start of a word from the table below, and click a suggestion. To change a filter, click its chip.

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
| `is:due`, `is:overdue`, `is:snoozed`, `due:today` | due now, more than three days late, due on a later day, due today |
| `is:later`, `is:upnext`, `is:dropped`, `is:read` | in the reading queue, in Up next, dropped from the queue, read |
| `length:<10m` | pages you can read in under 10 minutes |
| `is:reading` | unfinished articles in bookmarks and remembered pages, as in [Continue reading](read-it-later.md#pick-up-an-unfinished-article) |
| `is:remembered` | remembered pages instead of bookmarks |
| `is:stack`, `is:putaway` | stacks; stacks that are put away |
| `is:broken`, `is:duplicate` | broken links; pages saved more than once |
| `has:note`, `has:tag`, `has:cover`, `notag:true` | with a note, with a tag, with a picture, with no tags |
| `has:text`, `has:description` | with page text kept, with a description; `-has:text` and `-has:description` find pages still missing them |
| `has:copy` | with a [full copy](look-closer-at-a-bookmark.md#keep-a-whole-page) kept, on this machine or not |
| `created:2024-05`, `created:<30d` | added in May 2024; added in the last 30 days |
| `updated:`, `opened:`, `read:` | changed, last opened, or read on a date, written like `created:` |
| `match:OR` | any of the words instead of all of them |

`opened:` needs access to your browser history (Settings, Privacy).

**Words inside a page**: when Manicule keeps a page's [text](look-closer-at-a-bookmark.md), the search also finds the page by a word in that text, from three letters on. With the **Best** sort, these pages come after all others. Each shows the part of the text with your word in place of its folder. In a narrow list the words before it give way first. Point at the passage to see it all. A few things to know:

- `-word` looks at the title, address, tags and note only. A page that mentions the word somewhere in its text stays in the results.
- While you edit a smart collection, your words also find text inside bookmarks and remembered pages. The saved collection does not look inside pages, so it can have fewer results.
- In an ordinary search, for remembered pages add `is:remembered`, or use the launcher, which finds both.
- Spell words as the page does: `cafe` does not find "café", and a typing error finds nothing.

## Use the launcher
<!-- guide: commands palette.open; places Commands, Pages, Search with… -->

The launcher is one box that finds bookmarks, open tabs and pages from your history, sends a search to a website, and runs any of Manicule's actions by name. Use it when you do not remember a key.

**Keys**: `:` opens it in the full app and the side panel. Type a few words; the rows are grouped into **Commands**, **Pages**, **Address** and **Web** ([New Tab](#start-from-new-tab) has its own order). `↑` and `↓` move, `Tab` jumps to the next group, `Enter` runs the row, `Esc` closes. "Search bookmarks for …", at the top everywhere but New Tab, moves what you typed into the main search.

**Pages** holds your bookmarks, open tabs, remembered pages and history in one list, with the best match first. A page you chose before for the same words comes first, and each page is listed once. Last come up to five pages that have your words only in their kept text. If a page is already open, its row says **Switch to tab** or **Remembered · Switch to tab**, and `Enter` takes you to that tab. To open another copy, press `Shift+Enter`, or `Ctrl+Enter` (`Cmd+Enter` on Mac) to open it in the background.

On New Tab or in the toolbar popup, type a stack’s name and choose **Go to ‹name›** under **Commands**. On New Tab the web search comes first until you’ve chosen the stack for that text.

Website chips wrap to leave room to type. On New Tab, **Open Manicule** is the link in the top corner, above the box.

In the full app, `Shift+Tab` jumps back one group, and `Alt+G` (`Control+Option+G` on Mac) opens help for the selected command. The toolbar popup shows your browser’s assigned shortcuts beside the commands they run.

**Mouse**: open **Places** and click **Commands**. In the toolbar popup the launcher is already open; you can also right-click Manicule's icon and choose **Open launcher**.

**Example**: you want to sort a folder by name for good but do not know a key for it. Press `:`, type `sort folder`, and press `Enter` on **Sort folder by name**.

Open tabs and history are listed only if you allow it. Turn on each one in Settings, **Privacy**.

## Go to an address
<!-- guide: places Address -->

Type an address in the launcher or in New Tab's box, as you would in the browser's address bar. The first row says where you will go, such as **Go to example.com**. If you saved that page, the row shows its title and the address.

**Keys**: `Enter` goes there: in the same tab from New Tab and the full app, in a new tab from the side panel and the toolbar popup. `Shift+Enter` always opens a new tab, and `Ctrl+Enter` (`Cmd+Enter` on Mac) opens one in the background.

**Mouse**: type the address and click the first row.

**Example**: open a new tab, type `example.com` and press `Enter`.

**When you meant to search**: some names of files are addresses too. `notes.md` and `TODO.md` end in `.md`, which is a real ending for websites, like `.com`. To search for one instead:

- Press `Alt+Enter` (`Option+Enter` on Mac) to search the web for it.
- Put it in quotes, `"notes.md"`, to look through your bookmarks.
- Or move down with `↓`: matching bookmarks are still listed below the address.

Text with a space in it is always a search.

**One word**, such as `printer`, could be a device on your own network. `Enter` does what it does for any other word, and **Go to http://printer/** is also in the list. Type `http://printer` to make it the first row.

If you leave out `https://`, Manicule adds it. It adds `http://` instead for `localhost`, for number addresses such as `192.168.1.1`, for names ending in `.local`, and for addresses with a port such as `nas:8080`. Type `http://` or `https://` yourself to choose.

**On New Tab, an address that starts with a number**, such as `192.168.1.1`, needs `Space` or `/` first only when a frequently used bookmark has that first number, because that digit then opens the bookmark while the box is empty. Pasting it works without that.

If the browser refuses to open an address, "Couldn't open" and the address appear under the box, and what you typed stays.

## Search a website from the launcher
<!-- guide: commands searchProvider.add searchProvider.update searchProvider.delete searchProvider.import searchProviderGroup.add searchProviderGroup.update searchProviderGroup.delete -->

The launcher can send what you type to a website's own search, such as YouTube, Wikipedia or Amazon. Each website has a short trigger word. Nothing you type is sent to a website until you choose one, go to an address or search the web.

**Keys**: in the launcher, type a trigger and a space, such as `yt ` for YouTube, or `!yt`. A chip shows the website; the rest of what you type goes to it. `Backspace` in an empty box removes the chip.

Select all the words and type or paste over them to start fresh without the website chips. To keep the chips, delete the words first.

Type `gp` then `Space` for Grokipedia, or `gpt` then `Space` for ChatGPT. You can also use `!gp` for Grokipedia and `!gpt` or `!chatgpt` for ChatGPT. For `!grok`, first open **Search providers** in Settings, type `grok` in the filter and turn on Grok.

If another website or group already uses one of these new triggers, it keeps it while active. If you already search Grokipedia or Grok through a website you added or edited, the built-in version stays off while yours is on.

**Your default search engine**: type `?` first in the launcher. A chip shows your default search engine, and the rest of what you type goes to it. `?` searches with your default search engine, the one your browser uses for its address bar. `Backspace` in an empty box removes the chip.

To choose from a list instead, type your words, move to **Search with…** at the end of the results and press `Enter`. The box shows the words the website will get. The websites you use most come first, each with its trigger beside it. `↑` and `↓` move, and `Enter` searches the website you are on. `Esc` goes back to your results. If a chip is already set, **Search with…** adds a second one instead; press `Enter` again to search both websites.

**Mouse**: type your words, click **Search with…** and click a website. To add, change or turn off websites, open Settings, **Search providers**. You can also make a group that searches several websites at once.

**Example**: press `:`, type `yt bread starter`, and press `Enter`. YouTube opens in a new tab with the results for "bread starter". Type `?bread starter` instead to search with your default search engine.

## Save a search as a smart collection
<!-- guide: commands search.save smartCollection.save smartCollection.rename smartCollection.update smartCollection.sort smartCollection.reorder smartCollection.resetToDefault smartCollection.delete smartCollection.undo smartCollection.reset smartCollection.restore place.renameSmartCollection place.deleteSmartCollection smartCollection.move; places Smart collections -->

`/` or **Places** › **Search** selects the whole query, filters included. Type to replace it, or press `End` to add words. Leaving the collection discards unsaved changes.

A smart collection is a saved search with a name. It sits in the places panel under **Smart collections**, which opens with a click, and shows every bookmark that matches, including ones you save later. It is not a folder: a bookmark can be in many smart collections at once. Manicule starts you with a few, such as Recently added, Untagged, Videos and Quick reads. Look for the hourglass next to **Quick reads**: it shows pages in Read later that take less than ten minutes. The clock marks **Last opened** and browser history.

**Keys**: with the search box focused, `Ctrl+S` saves the search as a smart collection. In the places panel, `J` and `K` move a smart collection down or up. `u` takes back any change.

**Mouse**: while searching, open the **⋯** menu beside the list's heading and choose **Save as smart collection**. On a smart collection, the same menu has **Rename**, **Delete**, and **Reset to default** for one Manicule made that you changed. If you change a smart collection's search, the box offers **Update** or **Save as new**. In the launcher, **Restore default smart collection** brings back one you deleted.

**Example**: you often look for short articles. Search `type:article length:<10m`, press `Ctrl+S`, and name it `Short reads`. It is now under Smart collections in the places panel, and new short articles show up in it on their own.

## Start from New Tab
<!-- guide: places Frequently used -->

Manicule is your New Tab page. A new tab shows what needs your attention, the reminders that are due and the pages in Up next, each only when there is something to show. Below them is **Frequently used**, the nine bookmarks you open most. Its box is the launcher: typing finds bookmarks, remembered pages, open tabs, history and commands, and a trigger such as `yt` searches that site. `Enter` goes to the address you typed, if it is one ([Go to an address](#go-to-an-address)). Otherwise it opens the first row: a page you chose before for the same words, or one you use often whose title or site has the words you typed. If there is no such page, the first row is **Search the web for …**.

Your other matching pages are listed below the web search, and up to three commands below them. Choose a page there once with `↓` and `Enter`, and the next time you type the same words it comes first. `Alt+Enter` (`Option+Enter` on Mac) always searches the web.

**Keys**: with the box empty, `1` to `9` open the frequently used bookmark in that slot. Start typing to search. A number that has no bookmark is typed; to search for one that has, press `/` or `Space` first. Arrow keys move between rows and `Enter` opens one. `Esc` clears the box, and from a row goes back to it.

**Mouse**: click any row. Type in the box to search.

**Example**: open a new tab and press `1` to go straight to the site you use most.

To keep the browser's own New Tab instead, choose **The browser's own** for **New Tab** in Settings, General. While Manicule is the New Tab, the browser adds a bar at the bottom of the page; to hide it, right-click it and choose "Hide footer on New Tab page".
