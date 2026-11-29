# Markdown files and the helper

Back to the [guide](README.md).

## Set up the helper
<!-- guide: commands copy.read -->

The helper is a small, optional program on your computer. With it, Manicule also writes each bookmark's tags, note and other details as a Markdown file (a plain text file) in a folder you choose. A sync tool such as Syncthing can then carry those files to your other computers, and you can read and edit them in any text editor. The helper also lets Manicule make backups on a schedule and follow your Omarchy desktop theme.

Without the helper, Manicule works on its own and keeps everything in the browser.

The helper runs on Linux and on Macs with Apple silicon.

**Keys**: none; setup happens in Settings.

**Mouse**: open Settings, **Markdown files and helper**. The status reads "Off", "Waiting for the helper" or "Connected ✓".

1. Click **Set up the helper**, then **Allow helper connection**. The browser asks whether Manicule may talk to programs on your computer.
2. Settings shows a one-line installer with a **Copy** button. Paste it into a terminal and run it. It looks like this, with your own code at the end:

   ```sh
   curl -fsSL https://github.com/bendecastro/manicule-releases/releases/latest/download/install.sh | sh -s -- --extension-id <id>
   ```

3. Settings turns to "Connected ✓" by itself. If it does not within 10 minutes, click **Check again**.

**Example**: you use Manicule on two computers. Set up the helper on both, choose the same synced folder, and a note you add on one shows up on the other.

The helper updates itself when Manicule does. If an update fails, Settings shows **Update helper**.

If a file another computer synced has page text or a picture this browser does not have yet, Manicule reads it from the folder when you open the bookmark.

## The Markdown folder

By default the files go to a Manicule folder in your Documents folder.

**Keys**: none.

**Mouse**: in Settings, **Markdown files and helper**, click **Choose folder…**. Manicule writes every bookmark into the new folder and leaves the old files where they are; you can delete them.

**Example**: you keep everything you sync in one folder. Choose it, and from then on your bookmarks' files are written there.

What happens to the files:

- Every bookmark is written once at the start, and then again each time it changes. Settings shows the progress and when files were last saved.
- Files you edit, or that your sync tool brings from another computer, are read back into Manicule. When a file and Manicule disagree, the one changed later wins.
- A file Manicule cannot read is listed in Settings and changes nothing.
- A deleted bookmark's file moves to a hidden trash folder and is deleted after 30 days.

How the files are laid out is described in the [Markdown format](https://github.com/bendecastro/manicule-releases/blob/main/FORMAT.md).

For bug reports, Settings has a folded **For the nerds** part with version details and the helper's command-line commands, each with **Copy**.

## Let an AI agent read your bookmarks
<!-- guide: commands bookmark.search bookmark.list setting.get setting.set plan.discard -->

With the helper set up, an AI agent on your computer (such as Claude Code or Codex) can search your bookmarks and list a folder, a smart collection or a place such as Read later. It can also read your settings and change most of them; it never sees your AI key and never changes the **Agents** part of Settings. When an agent wants to delete bookmarks or change many at once, it gets a plan first and has to confirm it, and Settings' **Require a click in Manicule** decides which changes wait for your click. An agent can drop a plan it no longer wants. These commands are for agents, so they have no keys and no button.

**Keys**: none.

**Mouse**: none.

An agent runs them from a terminal, for example `manicule-helper bookmark search "rust"`. Agents that use MCP (a common way for agents to call tools) can run `manicule-helper mcp` instead. Manicule must be open in your browser for them to answer.

**Example**: you ask an agent to find the article you saved about sourdough last spring. It runs the search and gives you the link.

## Remove the helper

**Keys**: none.

**Mouse**: in Settings, **Markdown files and helper**, click **Turn off**. Manicule stops using the helper.

To remove the helper's program from your computer, run this in a terminal:

```sh
manicule-helper uninstall
```

It lists what it will remove and asks before removing anything. It keeps your Markdown files.

**Example**: you stop syncing between computers. Click **Turn off**, then run the line above.
