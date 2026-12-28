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

**Example**: you want a backup every day. Set up the helper; Manicule then saves one every day unless you change **Scheduled backup** under **Backup**.

The helper updates itself when Manicule does. If an update fails, Settings shows **Update helper**.

## Details for a bug report

The folded **For the nerds** part of Settings, **Helper** shows version details, what Manicule did in the background in the last hour, and the helper's command-line commands.

**Keys**: none.

**Mouse**: in Settings, **Helper**, open **For the nerds** and click **Copy all** beside **Details**.

## Where backups go

Scheduled backups stay on this computer, outside your library, in Manicule's own app folder: `~/.local/share/manicule/backups` on Linux, `~/Library/Application Support/Manicule/backups` on a Mac.

**Keys**: none.

**Mouse**: in Settings, **Backup**, click **Choose folder…** next to **Backup folder** to keep them somewhere else. The backup folder cannot be inside your library folder. Backups already written stay where they are.

## Let an AI agent use your bookmarks

With the helper set up, an AI agent on your computer can search and change your bookmarks. See [Use Manicule from an AI agent](use-manicule-from-an-ai-agent.md).

## Remove the helper

**Keys**: none.

**Mouse**: in Settings, **Helper**, click **Turn off**. Manicule stops using the helper.

To remove the helper's program from your computer, run this in a terminal:

```sh
manicule-helper uninstall
```

It lists what it will remove and asks before removing anything. It keeps your folder settings and the files in those folders.

**Example**: you no longer want scheduled backups. Set **Scheduled backup** to **Off** under **Backup**. Turning off the helper alone leaves the schedule in place. After a successful backup, the next run without the helper reports a failure. **Export** and **Import** still work.
