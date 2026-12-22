# Look closer at a bookmark

Back to the [guide](README.md).

## See and edit a bookmark's details
<!-- guide: commands move.into item.edit item.note bookmark.update bookmark.editFields -->

The details show one bookmark the same way whatever it is: its title, a short line of facts (who made it, when, how long), its address, one main button, what it is (the text, the video, the picture), your note and tags, and the copies Manicule kept. Its folder, type, due date, reading queue, reading time and when you added it are folded under **Details**. You can change them right there.

**Keys**: `l` (or `→`) shows the details of the bookmark you are on. `e` starts editing at the title; `Tab` moves on to the address, note, tags, folder and type without saving. `F2` goes to the title, `t` to the tags, `n` to the note, and `m` opens Move to. `Esc` saves and leaves edit mode. `Enter` in the title, address or note also saves. `Ctrl+Z` takes back the last edit.

**Mouse**: click a bookmark, then click any field in the details to change it; click **Details** to unfold the rest. A row's edit button, or **Edit in details…** in its menu, does the same.

**Example**: press `n` on a bookmark and type "Ask Sam about this". Press `Esc` to save the note.

## Read, watch or view a bookmark
<!-- guide: commands pageText.delete pageText.restore video.fillChannel item.deletePageText -->

Manicule shows each bookmark as what it is, from what it kept when you saved it. The live website only opens when you ask.

- **Article**: the page's text in a calm reading view (the reader), with the author and reading time. Your reading position is kept on this computer. Reaching the end marks it read.
- **Video**: the thumbnail, length and chapters. **Play here** plays it inside Manicule; for YouTube this needs your permission once. **Copy for yt-dlp** copies a command that downloads the video. Once you have allowed Play here, Manicule fills in a missing channel from YouTube or Vimeo, once.
- **Image**: the picture fitted to the column, with its size, source page and main colours.
- **Link**: the page's summary, with its picture beside it when there is one.

When the page is gone, a notice above the main button says so and links to the Wayback Machine.

**Keys**: `l` on a bookmark shows its panel. In the reader, `j` and `k` move by paragraph, `Enter` opens the original page, and `Esc` steps back.

**Mouse**: click a bookmark. For an article, **Read** and **Read again** open focus view at the beginning. **Resume at N%** takes you to your saved place, marked "You stopped here, N% in". To visit the live site, choose **Open** from the button's menu. **Delete page text** beside the Text copy under **Kept copies** removes the text Manicule kept, and can be undone; the bookmark stays.

In focus view, an article with saved text shows its title, source and reading time when available. To see the address, author, date and other fields, click **Details** or `Tab` to it and press `Enter`. Close **Details** the same way to return to your place. The edit keys also reveal the fields: for example, press `n` to add a note, then `Esc` to save and return to reading.

To change how articles look, click **Text** above the article, or `Tab` to it and press `Enter`. The panel stays open so you can compare changes. Click a choice, or use `Tab` and `Shift+Tab` to move between controls and `Space` to choose. `Esc` closes the panel and returns to **Text**. Your choices apply immediately and carry over to other articles.

- **Font**: choose **Theme font**, **Serif** or **Mono**.
- **Size**: use **−** and **+** to move between four sizes. The number between them shows the current size in pixels.
- **Line spacing**: choose **Compact**, **Normal** or **Relaxed** without changing the text size.
- **Line width**: choose **Narrow**, **Normal**, **Wide** or **Full**. Full uses all the space between the margins. In a narrow window several choices may look the same.
- **Alignment**: **Left** is the default. **Justified** lines up both edges of a paragraph except on its last line.
- **Page theme** (only in focus view): **App** follows Manicule’s current colours. **Paper**, **Light** and **Dark** change the reading page without changing the rest of Manicule. To follow the app again without resetting the font or spacing, choose **App**.

**Reset** in either Text panel restores all six reader defaults, including **App**. It leaves the app theme alone. Changing the text, resizing the window or switching to **Focus view** keeps your place without marking more of the article read.

**Example**: on a train with no signal, open a saved article with `l`. The text is there to read, because Manicule kept it when you saved it.

Manicule keeps page text only when **Page text** is on in the save form. Choose the default in Settings, **Copies**.

## Focus on one bookmark
<!-- guide: commands focusView.nextPrevious focusView.imageSize -->

Focus view fills the tab with one bookmark's panel, for reading or looking at a picture without the sidebar and list.

**Keys**: press `l` on a bookmark to open wide details, then `l` again for focus view. On a video, image or link, `]` and `[` go to the next and previous bookmark. On an image, `Space` switches between actual size and fitted; at actual size, `h` `j` `k` `l` and the arrows move around the picture. `h` or `Esc` steps back out.

**Mouse**: click **Focus view** above wide details. On a video, image or link, use the **Previous** and **Next** buttons above the view. Click an image, or its **Actual size** / **Fit** button, to zoom.

**Example**: go to the Images smart collection, press `l` twice on the first picture, and press `]` to look through them one by one.

## Save a copy to your computer
<!-- guide: commands item.saveAs -->

Save as stores a copy of a bookmark as a file on your computer: an article's text, an image's original picture, or the page's screenshot. A video has **Copy for yt-dlp** instead.

**Keys**: `Ctrl+S` (`Cmd+S` on a Mac) on a bookmark row opens the browser's Save as window.

**Mouse**: right-click a row and choose **Save as…**, or click **Save as…** in the details.

**Example**: you want to keep a diagram. Press `Ctrl+S` on the image bookmark and save the picture to your Downloads folder.

The first time, the browser asks for permission to save files. In the search box, `Ctrl+S` saves the search as a smart collection instead (see [Find anything](find-anything.md#save-a-search-as-a-smart-collection)).
