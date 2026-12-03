# The helper

Back to the [guide](README.md).

## Set up the helper

The helper is a small, optional program on your computer. It lets Manicule make backups on a schedule, follow your Omarchy desktop theme, and be reached by an AI agent.

Without the helper, Manicule works on its own and keeps everything in the browser.

The helper runs on Linux and on Macs with Apple silicon.

**Keys**: none; setup happens in Settings.

**Mouse**: open Settings, **Helper**. The status reads "Off", "Waiting for the helper" or "Connected ✓".

1. Click **Set up the helper**, then **Allow helper connection**. The browser asks whether Manicule may talk to programs on your computer.
2. Settings shows a one-line installer with a **Copy** button. Paste it into a terminal and run it. It looks like this, with your own code at the end:

   ```sh
   curl -fsSL https://github.com/bendecastro/manicule-releases/releases/latest/download/install.sh | sh -s -- --extension-id <id>
   ```

3. Settings turns to "Connected ✓" by itself. If it does not within 10 minutes, click **Check again**.

**Example**: you want a backup every day. Set up the helper, then turn on scheduled backups under **Backup**.

The helper updates itself when Manicule does. If an update fails, Settings shows **Update helper**.

## The helper's folder

By default the helper uses a Manicule folder in your Documents folder; scheduled backups go beside it.

**Keys**: none.

**Mouse**: in Settings, **Helper**, click **Choose folder…**. Files already in the old folder stay where they are; you can delete them.

For bug reports, Settings has a folded **For the nerds** part with version details and the helper's command-line commands, each with **Copy**.

## Let an AI agent use your bookmarks

With the helper set up, an AI agent on your computer can search and change your bookmarks. See [Use Manicule from an AI agent](use-manicule-from-an-ai-agent.md).

## Remove the helper

**Keys**: none.

**Mouse**: in Settings, **Helper**, click **Turn off**. Manicule stops using the helper.

To remove the helper's program from your computer, run this in a terminal:

```sh
manicule-helper uninstall
```

It lists what it will remove and asks before removing anything. It keeps the files in the helper's folder.

**Example**: you no longer want scheduled backups. Click **Turn off**, then run the line above.
