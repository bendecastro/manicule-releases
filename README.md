# Manicule

[![Built with Agent Concepts](https://img.shields.io/badge/built%20with-Agent%20Concepts-cba6f7?style=flat-square&labelColor=1e1e2e)](https://github.com/bendecastro/agent-concepts)
[![License: MIT](https://img.shields.io/badge/license-MIT-313244?style=flat-square&labelColor=1e1e2e)](LICENSE)<br>
<sub>Built with <a href="https://github.com/bendecastro/agent-concepts"><strong>Agent Concepts</strong></a> — pressure-tested skills for coding agents.</sub>

**Manicule helps you find and use the pages you've saved, starting with the bookmarks already in your browser.**

Search for a word you remember from the page, have it come back on the day you need it, or ask your AI assistant to go through your bookmarks for you. There's no account to create, and you can do everything from the keyboard.

See everything it can do in the **[user guide](guide/README.md)**.

## Put your bookmarks to work

You save pages to use later, then forget they're there. Connect your AI assistant to Manicule and it can go through them for you. Ask it things like:

- "My bookmarks are a mess. Sort them out."
- "Plan me a week in Japan from the pages I've kept."
- "What have I been meaning to do and never got around to?"

It can use your bookmarks, tags and notes, and the pages you asked Manicule to remember without bookmarking.

Or let it surprise you. The more you keep, the more it can find.

![A chat in the Claude app. Asked to find something useful in someone's Manicule bookmarks, Claude suggests checking old crypto platforms for forgotten money and lists the steps it would take.](guide/images/ask-your-assistant.png)

*Example conversation, taken from a real one.*

Deletions and changes to more than 25 bookmarks start as a plan for you to approve, and you can undo most changes in Manicule.

This works with AI apps on your computer that support MCP. You need the helper (section 2), and what the assistant reads may be sent to its AI service. **[Connect your assistant](guide/use-manicule-from-an-ai-agent.md)**

## Install with your AI

Give your AI coding agent the link to this page, https://github.com/bendecastro/manicule-releases, and ask it to install Manicule and the helper for you. The steps below are written so it can follow them exactly. Three things need you: clicking in the browser, allowing the helper connection, and choosing how to set up a library if you want one.

## 1. Install the extension

Manicule works in Chrome, Brave, Edge and other Chromium browsers. It is not in the Chrome Web Store yet, so you load it into the browser from a folder.

1. Download https://github.com/bendecastro/manicule-releases/releases/latest/download/manicule-extension.zip.
2. Unzip it into a folder you keep, for example `Manicule-extension` in your home folder's Documents. The browser loads the extension from that folder, so do not delete it.
3. Open your browser's extensions page (in the browser menu, under **Extensions**) and turn on **Developer mode**.
4. Click **Load unpacked** and choose that folder (the one containing `manifest.json`).
5. Check: Manicule appears in the list with the ID `cihgdfpcmbllmmefmdimhppjapoioiaa`, and Alt+Shift+M (Option+Shift+M on a Mac) opens it.

To update: download the zip again, replace the folder's contents with the new files, then restart the browser. To update without a restart, click the reload button on Manicule's card on the extensions page.

## 2. Install the helper (optional)

The helper is a small program that keeps your library folder (section 3), takes scheduled backups and lets AI agents on your computer reach Manicule. On Omarchy, it also lets Manicule follow your desktop theme. It runs on Linux (x64 and arm64) and on Macs with Apple silicon. Without it, Manicule keeps everything in the browser. The installer sets it up for Chrome, Chromium, Brave, Edge, Vivaldi and Helium.

1. In Manicule, press `g` then `,` to open Settings, and go to **Settings › Setup › Helper**.
2. Click **Set up the helper**, then **Allow helper connection**, and accept the browser's prompt. If Settings asks you to reload Manicule, do so.
3. Run the one-line installer in a terminal. Settings shows it with a **Copy** button; it is:

   ```sh
   curl -fsSL https://github.com/bendecastro/manicule-releases/releases/latest/download/install.sh | sh -s -- --extension-id cihgdfpcmbllmmefmdimhppjapoioiaa
   ```

4. Check: within a few seconds Settings shows **Connected ✓** with the helper's version, and `manicule-helper status` in a terminal opens with "✓ The helper is installed for" your number of browsers, then names them. If `manicule-helper` is not found, the installer printed the line to add to your shell's startup file. If Settings says it stopped watching, click **Check again**.

## 3. Share a library (optional)

A library is one copy of your bookmarks, with their folders, tags and notes, kept as files in a library folder. A sync app carries that folder between your computers, so every browser you connect shows the same bookmarks. A browser you do not connect keeps its own.

Before you start:
- Install the helper (section 2) on each computer.
- Turn off Chrome's own bookmark sync in every browser you connect, or Manicule refuses to connect it. Your phone is not part of the library yet, and with that sync off it no longer gets this computer's bookmarks through Google.
- Between computers, we recommend Syncthing in Send & Receive mode, between Linux and macOS only, with every file kept on both computers (hidden files too) and Max Conflicts not set to 0. Other setups are unverified: files may stay online, or conflicting edits may be lost.

Then open **Settings › Setup › Library** and follow [Share your library with your other browsers](guide/settings.md#share-your-library-with-your-other-browsers). [FORMAT.md](FORMAT.md) describes the files in the folder.

## Keys

Press `?` in Manicule to see every key, or read [Keys](guide/keys.md). To change the shortcuts that work in any tab, open **Settings › Setup › Browser shortcuts**; it links to the browser's own page for them.

## Backup

- **Export**, in **Settings › Setup › Backup**, saves one file. It holds the address, title, folder, tags and notes of each bookmark Manicule has data for (a tag or a note, for example), plus the pages you remembered without bookmarking them and your settings. In a browser connected to a library, that is normally every bookmark; elsewhere, bookmarks without such data are not in the file.
- **Import** reads that file back. It shows what will change first, and puts bookmarks this browser lacks into **Unsorted**. It also reads files from other browsers and bookmark apps.
- **Scheduled backup** needs the helper. It saves a backup every day unless you change it. See [Back up and import](guide/back-up-and-import.md).

License: MIT.
