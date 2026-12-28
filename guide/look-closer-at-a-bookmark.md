# Look closer at a bookmark

Back to the [guide](README.md).

## See and edit a bookmark's details
<!-- guide: commands move.into item.edit item.note bookmark.update bookmark.editFields -->

The details show one bookmark the same way whatever it is: its title, a short line of facts (who made it, when, how long), its address, one button that opens or reads it, what it is (the summary, the video, the picture), your note and tags, and the copies Manicule kept. A filled heart before the facts marks a favorite. Its folder, stacks, type, due date, reading queue, reading time and when you added it are folded under **Details**. You can change the title, address, note, tags, favorite, folder, type and due date right there. Everything else you can do with a bookmark is in its row's menu (right-click the row), with its key beside it.

A long address ends in **…** after three lines. To see it all, press `l` again or click **Focus view**. In the article reader, open **Details**.

**Keys**: `l` (or `→`) shows the details of the bookmark you are on. `e` starts editing at the title; `Tab` moves on to the address, note, tags, folder and type without saving. `F2` goes to the title, `t` to the tags, `n` to the note, and `m` opens Move to. `Esc` saves and leaves edit mode. `Enter` in the title or address also saves. In the note, `Enter` and `Shift+Enter` start a new line. `Ctrl+Z` takes back the last edit.

**Mouse**: click a bookmark, then click any field in the details to change it; click **Details** to unfold the rest. A row's edit button, or **Edit** in its menu, does the same.

**Example**: press `n` on a bookmark and type "Ask Sam about this". Press `Esc` to save the note.

## Read, watch or view a bookmark
<!-- guide: commands pageText.delete pageText.restore video.fillChannel item.deletePageText wayback.open image.openSourcePage image.copy video.openAtSavedTime video.copyForYtDlp -->

Manicule shows each bookmark as what it is, from what it kept when you saved it. The live website only opens when you ask.

- **Article**: its summary, author and reading time. **Read** opens the page's text in a calm reading view that fills the tab (the reader). Your reading position is kept on this computer. Reaching the end marks it read.
- **Video**: the thumbnail, length and chapters. The play button on the thumbnail plays it inside Manicule; for YouTube this needs your permission once. **Open at** the saved time, in the row's menu, opens the site where you stopped. **Copy for yt-dlp**, there too, copies a command that downloads the video. Once you have allowed playing here, Manicule fills in a missing channel from YouTube or Vimeo, once.
- **Image**: the picture fitted to the column, with its size, source page and main colours. Click a colour to copy it. **Copy image** and **Open source page** are in the row's menu.
- **Link**: the page's summary, with its picture beside it when there is one.

When the page is gone, a notice above the button says so; in the reader the notice is above the text. **Open saved copy** in the row's menu and in the launcher goes straight to what Manicule kept of the gone page, when it is on this machine: the [full copy](#keep-a-whole-page), or else the text of an article. **Look on the Wayback Machine** in the row's menu and in the launcher opens archived copies of it, for a page that timed out too. If you change a bookmark's address, the text it already kept stays, and the reader says which address it is from; to keep the present page's text instead, open that page and save it again with **Page text** on.

**Keys**: `l` on a bookmark shows its details, and `l` again opens an article in the reader. There, `j` and `k` move by paragraph. `Space` or `Page Down` goes forward a page, `Shift+Space` or `Page Up` goes back. The pages overlap so you can pick up the next line. `Enter` opens the original page, and `Esc` steps back to the details.

**Mouse**: click a bookmark. For an article, **Read** and **Read again** open the reader at the beginning. **Resume at N%** on the row or in details takes you to your saved place, marked "You stopped here, N% in". To visit the live site, right-click the row and choose **Open**. **Delete page text** in the same menu removes the text Manicule kept, and can be undone; the bookmark stays. Searches stop finding the page by those words at once. This browser keeps the deleted text for Undo, for up to 30 days.

The reader starts with the article's title, source and reading time when available. To see the address, author, date and other fields, click **Details** or `Tab` to it and press `Enter`. Close **Details** the same way to return to your place. The edit keys also reveal the fields: for example, press `n` to add a note, then `Esc` to save and return to reading.

To change how articles look, click **Text** above the article, or `Tab` to it and press `Enter`. The panel stays open so you can compare changes. Click a choice, or use `Tab` and `Shift+Tab` to move between controls and `Space` to choose. `Esc` closes the panel and returns to **Text**. Your choices apply immediately and carry over to other articles.

- **Font**: choose **Theme font**, **Serif** or **Mono**.
- **Size**: use **−** and **+** to move between four sizes. The number between them shows the current size in pixels.
- **Line width**: choose **Narrow**, **Normal**, **Wide** or **Full**. Full uses all the space between the margins. In a narrow window several choices may look the same.

**Reset** restores all three. Changing the text or resizing the window keeps your place without marking more of the article read.

**Example**: on a train with no signal, press `l` twice on a saved article. The text is there to read, because Manicule kept it when you saved it.

Manicule keeps page text only when **Page text** is on in the [filing panel](save-a-page.md). Choose the default in Settings, **Saving and keeping**.

## Focus on one bookmark
<!-- guide: commands focusView.nextPrevious focusView.imageSize -->

Focus view fills the tab with one bookmark's panel, for reading or looking at a picture without the places panel and list.

In details or focus view, `Shift+Enter` opens the bookmark in a new tab. `Ctrl+Enter` (`Cmd+Enter` on a Mac) opens it in the background. Both open just this bookmark, even with others selected.

Open a page in the same tab from a folder, tag or collection and the browser’s Back button returns to the same bookmark with its details or focus view still open.

**Keys**: press `l` on a bookmark to open its details, then `l` again for focus view. On a video, image or link, `]` and `[` go to the next and previous bookmark. On an image, `Space` switches between actual size and fitted; at actual size, `h` `j` `k` `l` and the arrows move around the picture. `h` or `Esc` steps back out. The bookmark stays on the screen until you leave, even when it drops out of the list behind it, as a finished article does from Continue reading.

**Mouse**: click **Focus view** above the title in the details. On a video, image or link, use the **Previous** and **Next** buttons above the view. Click an image, or its **Actual size** / **Fit** button, to zoom.

**Example**: go to the Images smart collection, press `l` twice on the first picture, and press `]` to look through them one by one.

## Keep a whole page
<!-- guide: commands fullCopy.keep fullCopy.open fullCopy.name fullCopy.remove fullCopy.delete -->

A full copy is the whole page as you see it, with its layout and pictures, in one file of at most 30 MB. You can open it again when the website has changed or is gone.

Open the page in a tab first and scroll to its end, so that all its pictures load.

**Keys**: none of its own. Type `:` and then `full copy` on a bookmark or a remembered page, and choose **Keep full copy** or **Open full copy**. On a page found gone, type `saved copy` and choose **Open saved copy**.

**Mouse**: go to its row in Manicule, right-click it and choose **Keep full copy**. **Open full copy**, in the same menu, shows the copy in a new tab without asking the website for anything. Once a link check has found the page gone, **Open saved copy** takes its place, there and in the launcher.

The first time, a bar gives the reason and **Allow** opens the browser's question, which calls this access to all websites. The same permission lets the launcher list your open tabs. You can take both back in Settings, **Privacy**, with **Read open pages** and **Open tabs**.

**Example**: a recipe you love is on a small website. Open it, scroll to the end, and choose **Keep full copy** on its row. Search for `has:copy` to find every page you kept this way.

What a full copy cannot do:

- Videos and sound are left out, and buttons and menus on the page may do nothing.
- A PDF, a picture or another file opened in a tab cannot be kept this way; use **Save as…** below for a picture.
- If the page's address leads to another one, save the page under that one first. Manicule looks for a tab at the bookmark's own address, in an ordinary window of this browser profile.

No backup and no export holds full copies. In a library, each copy is a file in the library folder and travels to your other browsers; a large one can take a few minutes. Without a library it is in this browser only, and is lost when you remove Manicule or the browser profile. The details show a full copy with its date and size under **Kept copies**, or say that it is not on this machine.

To remove the full copy but keep the page, choose **Delete full copy…** in the row menu or the Launcher. This deletes earlier full copies too, on every computer. It cannot be undone. Wait for the library to catch up on every computer before keeping another copy or choosing **Bookmark this**. Otherwise an earlier copy can stay behind, or turning the page into a bookmark can delete a newer copy kept on another computer.

A copy whose **Keep full copy** you undid stays for Redo. If the page then has no full copy, the undone one is deleted when you delete the page for good, or when you keep another full copy and delete that.

If you repair a **Library marker conflict** by joining the other library, **Delete for good** no longer passes between this browser and the others for remembered pages they shared before. The page stays on the other side, and full copies of it can stay in your browsers and in the library folder.

If Manicule stops answering after you open a full copy, close that tab and wait, or restart the browser; nothing is lost.

## Save a copy to your computer
<!-- guide: commands item.saveAs -->

Save as stores a copy of a bookmark as a file on your computer: an article's text, an image's original picture, or the page's screenshot. A video has **Copy for yt-dlp** instead.

**Keys**: `Ctrl+S` (`Cmd+S` on a Mac) on a bookmark or a remembered page opens the browser's Save as window.

**Mouse**: right-click a row and choose **Save as…**.

**Example**: you want to keep a diagram. Press `Ctrl+S` on the image bookmark and save the picture to your Downloads folder.

The first time, the browser asks for permission to save files. In the search box, `Ctrl+S` saves the search as a smart collection instead (see [Find anything](find-anything.md#save-a-search-as-a-smart-collection)).
