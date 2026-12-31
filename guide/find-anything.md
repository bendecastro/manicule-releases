# Find anything

Back to the [guide](README.md).

## Search your bookmarks
<!-- guide: commands goTo.search usage.open usage.read -->

The search box looks through every bookmark's title, address, tags and note, in every folder, and through the page text Manicule keeps (see **Words inside a page** below). Going to another place clears the search. When nothing matches a search of plain words, a **Search the web** button opens the launcher with your words, ready to send to a website. Each result shows its folder, or a matching tag or the part of the note or page text with your word. Move to a result to see its folder and the first line of its note if they aren’t already shown and there’s room. Beside the tags, `+2` means two more tags didn’t fit. Point at the tags to see them all.

![A search for bookmarks tagged cooking that mention bread](images/search.png)

Results come in the order Manicule calls **Best**: the closest matches first, then the ones you open most. Manicule learns from the bookmarks you open and the words you picked them with. All of this stays on your computer.

In the full app and side panel, opening a result won’t move it up while you work through the list. Change the search, choose a sort or visit the place again to use what Manicule learned.

To narrow the list, choose **Tag**, **Folder**, **Type** or **Date** below the box. **More filters** lets you find a filter by name. Filters you use often get their own button and stay in **More filters** too. Once the row is full, they replace the buttons you use least. Look in **More filters** for a button that was replaced or doesn’t fit. If there’s only one button, it says **Filters**. Each choice adds a chip without replacing what you typed. Press `Esc` to go back a step without adding anything.

**Keys**: `/` opens the search box above the list. `Tab` takes a suggestion or moves to the filter buttons. Use `←` and `→` to choose a button, then `Enter` to add the filter or open its choices. `Tab` again goes to the selected result or the buttons for saving a changed smart collection. `↓` moves into the results and `Enter` opens one. `Esc` closes suggestions first, then clears the search or restores the saved query in a smart collection. Press `Esc` again to close the box. On a result, `g` then `w` shows it in its own folder.

**Mouse**: click the magnifier in the list heading, or **Search** in **Places**, and type. Type `#` for your tags, or the start of a word from the table below, and click a suggestion. To change a filter, click its chip.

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
| `expires:<1m` | remembered pages that will be forgotten within a month |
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
<!-- guide: commands palette.open; places Commands, Pages, More pages -->

The launcher is one box that finds bookmarks, open tabs and pages from your history, sends a search to a website, and runs any of Manicule's actions by name. Use it when you do not remember a key.

**Keys**: `:` opens it in the full app and the side panel. Type a few words. Web search normally comes first, but the selected row can be a page or a command below it. Type a space at the end to select web search. `↑` and `↓` move, `Tab` moves from the field to the website buttons, then through each group and back, `Enter` runs the row, `Esc` closes. If `↑` or `↓` has to wait, it moves from the row selected when the list is ready. With no selection, `↓` takes the first row and `↑` the last. To load a tag or search the launcher opened with, use `↓` to move past any matching pages to **Search bookmarks for …** and press `Enter`.

If the launcher keeps selecting a page or a command instead of web search, choose **Search the web** twice for the same words. Use the arrows and `Enter`, click the row or press `Alt+Enter` (`Option+Enter` on Mac). The launcher remembers that choice on this browser until you choose another page or destination for those words, here or on another computer in the same library.

To stop the launcher selecting a page, right-click its row and choose **Forget this suggestion**, or press `Shift+Delete` (`Fn+Shift+Delete` on Mac) with no text selected. The menu names the page or, for a row representing a whole site, the site. “Page suggestion forgotten” or “Site suggestion forgotten” confirms the change. Nothing is deleted from bookmarks or history. Use **Undo** while it shows. You can still choose a saved or open page by hand. Opening it from this browser’s launcher lets it be selected again; opening it from the bookmark list does not. Clearing search learning also ends these choices.

**Pages** holds your bookmarks, open tabs, remembered pages and history in one list, with the best match first. Each page is listed once. Look for the site’s icon and the site name beside the title. If two pages on the same site have the same title, part of each address tells them apart. Choose **More pages** to expand the list beyond the first eight. `Esc` collapses it. The list can include up to five pages that have your words only in their kept text. If a page is already open, its row says **Switch to tab** or **Remembered · Switch to tab**, and `Enter` takes you to that tab. To open another copy, press `Shift+Enter`, or `Ctrl+Enter` (`Cmd+Enter` on Mac) to open it in the background.

In the full app and side panel, type part of a folder, tag or stack name and choose **Go to …**. You can include a parent folder’s name to narrow the list. The launcher ignores a tag or search it filled in for you when looking for places. Type the whole name and press `Enter` to go straight there: `recipes` for a folder called Recipes, `#recipes` for the tag. Check the selected row if a command you chose before uses the same words.

On New Tab or in the toolbar popup, type a stack’s name and choose **Go to ‹name›** under **Commands**. Once you’ve chosen the stack, typing the same text selects it.

Website chips wrap to leave room to type. On New Tab, **Open Manicule** is the link in the top corner, above the box.

In the full app, `Shift+Tab` jumps back one group, and `Alt+G` (`Control+Option+G` on Mac) opens help for the selected command. In the toolbar popup, `Tab` moves through the buttons. The empty field has no default action. Type to search, then `Esc` to return to the page buttons. Hover over a page button or type a command to see its browser shortcut.

In the toolbar popup, press `Enter` to open the highlighted result directly. From the first selected page, `↑` reaches web search when enabled. Choose **More pages** to expand the list. If a saved match is still missing, choose **Search all saved pages in Manicule** just below **Pages**. This option can appear even in a short list, for example when only the app can show a match. It stays there if more results arrive or you press `Esc` to collapse the list.

Before typing in the toolbar popup, click a bookmark or use the arrow keys and `Enter`. **Frequently used** shows familiar bookmarks in address order, without New Tab’s numbers. The remaining rows come from this site and your library. **This page** closes the popup. **Switch to tab** goes to an open tab. Hold `Shift` for a new tab, or middle-click or hold `Ctrl` (`Cmd` on Mac) for a background tab. Right-click a suggested destination and choose **Forget this suggestion**, or select it and press `Shift+Delete`. Its **Undo** is separate from Save. You can choose a website under the field before typing. The cursor returns to the field.

To find a page without typing, click **Browse**, then a place such as **Bookmarks bar**, a folder and the page. **Back** retraces your steps. Type to search everywhere; clear the search to return to the same row. Private windows offer **Browse bookmarks** instead of suggestions and open pages privately.

In the toolbar popup, type `open`. Choose **Open Manicule** to open the app, or **Open in Manicule** to show the current bookmark or remembered page. Use the arrow keys to select the item command and press `Enter`, or click it. The launcher never selects it for you.

Choose **Open Manicule**, **Open side panel** or a **Go to** command and the launcher can select it next time you type the same words. Going to a folder, tag or stack by name in the full app or side panel isn’t learned. Cancelled or failed commands and actions in private windows don’t count.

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

A space at the end of an address is fine. Several words make a search.

**One word**, such as `printer`, is a search. To open a device on your network, add a slash: `printer/` shows **Go to http://printer/**.

If you leave out `https://`, Manicule adds it. It adds `http://` instead for `localhost`, for number addresses such as `192.168.1.1`, for names ending in `.local`, and for addresses with a port such as `nas:8080` (except port 443, which uses HTTPS). Type `http://` or `https://` yourself to choose.

**On New Tab, an address that starts with a number**, such as `192.168.1.1`, needs `Space` or `/` first only when a frequently used bookmark has that first number, because that digit then opens the bookmark while the box is empty. Pasting it works without that.

If the browser refuses to open an address, you’ll see “Couldn’t open” under the box. What you typed stays in the box.

## Search a website from the launcher
<!-- guide: commands searchProvider.add searchProvider.update searchProvider.delete searchProvider.import searchProviderGroup.add searchProviderGroup.update searchProviderGroup.delete -->

The launcher can send what you type to a website's own search, such as YouTube, Wikipedia or Amazon. Each website has a short trigger word. The search row shows the words the website will get, without your bookmark filters. If you turn on suggestions, the website can receive those words as you type.

With filters, words carried over from bookmark search or a pasted website trigger, suggestions stay off. Unless you choose a website, matching pages come first and web searches come last. For a malformed web address, an address with login details or a file address, only local results are available.

**Keys**: in the launcher, type `yt` and press `Tab` when shown to choose YouTube. `Space` leaves `yt` in your search. You can also type `!yt` anywhere, then press `Space`. `Backspace` right after Tab restores your word. Otherwise, in an empty box it removes the last website chip.

Select all the words and type or paste over them to start fresh without the website chips. To keep the chips, delete the words first.

Type `!` to see all triggers, most used first. As you type, closer matches come first. An exact trigger always wins.

Type `gp` then `Tab` for Grokipedia, or `gpt` then `Tab` for ChatGPT. You can also use `!gp` for Grokipedia and `!gpt` or `!chatgpt` for ChatGPT. For `!grok`, first open **Search providers** in Settings, type `grok` in the filter and turn on Grok.

If another website or group already uses one of these new triggers, it keeps it while active. If you already search Grokipedia or Grok through a website you added or edited, the built-in version stays off while yours is on.

**Your default search engine**: type `?` first in the launcher. A chip shows your default search engine, and the rest of what you type goes to it. `?` searches with your default search engine, the one your browser uses for its address bar. `Backspace` in an empty box removes the chip.

Press `Tab` to reach the website buttons. Use the arrow keys, then `Space` or `Enter`. **More** lists every enabled website A–Z. Type the start of a word or trigger, then press `Enter` to toggle its chip. `Esc` or `Tab` returns to the button or search box. Choose several websites to search them together, or choose one again to remove it. Press `Enter` in the field to search.

**Mouse**: click a website under the box or choose one from **More**. To search just that website straight away, `Shift`-click for a new tab or `Ctrl`-click (`Cmd`-click on Mac) for a background tab. Your default search engine always comes to the front.

In **Settings → Search providers**, turn **Button** on to show a website under the box. To add, change or turn off websites, open Settings, **Search providers**. You can also make a group that searches several websites at once.

**Example**: press `:`, type `yt`, press `Tab`, type `bread starter`, and press `Enter`. YouTube opens in a new tab with the results for "bread starter". Type `?bread starter` instead to search with your default search engine.

## Save a search as a smart collection
<!-- guide: commands search.save smartCollection.save smartCollection.rename smartCollection.update smartCollection.sort smartCollection.reorder smartCollection.resetToDefault smartCollection.delete smartCollection.undo smartCollection.reset smartCollection.restore place.renameSmartCollection place.deleteSmartCollection smartCollection.move; places Smart collections -->

`/` or **Places** › **Search** selects the whole query, filters included. Type to replace it, or press `End` to add words. Leaving the collection discards unsaved changes.

A smart collection is a saved search with a name. It sits in the places panel under **Smart collections**, which opens with a click, and shows every bookmark that matches, including ones you save later. It is not a folder: a bookmark can be in many smart collections at once. Manicule starts you with a few, such as Recently added, Untagged, Videos and Quick reads. Look for the hourglass next to **Quick reads**: it shows pages in Read later that take less than ten minutes. The clock marks **Last opened** and browser history.

A smart collection remembers its sort, even for `is:remembered`. Press `s` or use the heading’s **⋯** menu to choose an order. One you save without an order uses **Best**.

**Keys**: with the search box focused, `Ctrl+S` saves the search as a smart collection. In the places panel, `J` and `K` move a smart collection down or up. `u` takes back any change.

**Mouse**: while searching, open the **⋯** menu beside the list's heading and choose **Save as smart collection**. On a smart collection, the same menu has **Rename**, **Delete**, and **Reset to default** for one Manicule made that you changed. If you change a smart collection's search, the box offers **Update** or **Save as new**. In the launcher, **Restore default smart collection** brings back one you deleted.

**Example**: you often look for short articles. Search `type:article length:<10m`, press `Ctrl+S`, and name it `Short reads`. It is now under Smart collections in the places panel, and new short articles show up in it on their own.

## Start from New Tab
<!-- guide: places Frequently used -->

Manicule is your New Tab page. A new tab shows what needs your attention, the reminders that are due and the pages in Up next, each only when there is something to show. Below them is **Frequently used**, the nine bookmarks you open most. Its box is the launcher: typing finds bookmarks, remembered pages, open tabs, history and commands, and `yt` then `Tab` chooses YouTube. `Enter` goes to the address you typed, if it is one ([Go to an address](#go-to-an-address)). Otherwise it runs the selected row. For ordinary words, **Search the web for …** comes first, but a familiar page or a command you chose before can be selected below it.

Below the pages are up to three commands. If `↓` and `Enter` have to wait, the launcher moves down from the selection when the list is ready and opens the row it reaches. Choose a page with `↓` and `Enter`, and the next time you type the same words it is selected if available. `Alt+Enter` (`Option+Enter` on Mac) runs the web search when available. With filters or a pasted website trigger, `Enter` opens the first matching page or does nothing if there isn’t one.

**Keys**: while the box is empty, `1` to `9` open the frequently used bookmark with that number, also from a row. Start typing to search. A number that has no bookmark is typed; to search for one that has, press `/` or `Space` first. Arrow keys move between rows and `Enter` opens one. `Esc` clears the box, and from a row goes back to it.

**Mouse**: click any row. Type in the box to search.

**Example**: open a new tab and press `1` to go straight to the site you use most.

To keep the browser's own New Tab instead, choose **The browser's own** for **New Tab** in Settings, General. While Manicule is the New Tab, the browser adds a bar at the bottom of the page; to hide it, right-click it and choose "Hide footer on New Tab page".
