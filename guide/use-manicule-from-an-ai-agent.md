# Use Manicule from an AI agent

Back to the [guide](README.md).

## Connect an AI app

Only connect an AI app you trust. It can read and change your bookmarks and most settings, and may send what it reads to its AI service. Use an app on this computer that supports MCP, a way to run tools like Manicule. Web and mobile chats can’t start the helper.

[Set up the helper](markdown-files-and-the-helper.md#set-up-the-helper). Keep your browser open. In Manicule, open **Settings › Agents** and make sure **Reachable by agents** is on.

### Claude Desktop

Try the file first. You won’t need to open Terminal or install Node.js. If you already connected Manicule, don’t add it a second time.

1. Under **Assets** on the [latest release](https://github.com/bendecastro/manicule-releases/releases/latest), download `manicule.mcpb`. Open it in Claude Desktop and choose **Install**.
2. Leave **Helper path** blank. If Claude Desktop can’t find the helper, open **Settings › Agents › Connect an AI app** in Manicule. Under **MCP settings**, copy just the path after `"command":` without the quotes and paste it into **Helper path**. If you use several browser profiles, enter the **Profile name** from **Settings › Agents**.
3. Ask Claude to rename one bookmark. Find the edit in Manicule’s **Activity** and choose **Undo** to put the old name back.

To disconnect, remove Manicule from Claude Desktop’s extensions.

#### If the file isn’t listed or won’t open

1. Open **Terminal**. Paste this line and press Enter:

   ```sh
   ~/.local/bin/manicule connect --client claude-desktop
   ```

2. Quit Claude Desktop fully, not just its window, then open it again.
3. Ask Claude to rename one bookmark. Find the edit in Manicule’s **Activity** and choose **Undo** to put the old name back.

To disconnect after using Terminal, paste this line there and press Enter. Quit Claude Desktop and reopen it.

```sh
~/.local/bin/manicule connect --client claude-desktop --disconnect
```

### Other AI apps

Open your AI app’s settings and look for **MCP servers** (the tools the app can start). Choose the option to add a local server. In Manicule, open **Settings › Agents › Connect an AI app**.

- If the app asks for a command, copy **Command** and paste it into the command field.
- If it asks for JSON (settings written as text), copy **MCP settings** and paste them into the empty settings file. If the file already has settings, don’t paste over them. For a file that uses `mcpServers`, run this in Terminal instead, replacing the path in quotes with the location shown by the app:

  ```sh
  ~/.local/bin/manicule connect --config "~/path/to/settings.json"
  ```

Quit the AI app fully and reopen it. Try renaming a bookmark and undoing the edit in **Activity**.

To disconnect, remove the Manicule server you added in the app or the `manicule` entry you pasted. If you used Terminal, use the same path again:

```sh
~/.local/bin/manicule connect --config "~/path/to/settings.json" --disconnect
```

Quit the AI app and reopen it. Disconnect removes the entire `manicule` entry, including custom settings. It leaves the file and the `mcpServers` section in place, even if empty.

### Check a connection before you make it

Add `--dry-run` to either connection command to check the file without writing it. To see the settings alone, run `~/.local/bin/manicule connect --print`. With several browser profiles, add `--profile "Work"` using the name in **Settings › Agents**. Running the command again without `--profile` keeps the profile you chose.

For deletions and large changes, the AI app gets a plan to confirm. **Require a click in Manicule** controls which plans also wait for you in **Activity**. Choose **Apply** or **Discard** there. You can’t undo replacing the whole library from a file or clearing search learning. An AI app can’t empty Trash.

## Let an AI agent use your bookmarks
<!-- guide: commands bookmark.search bookmark.list searchProvider.list setting.get setting.set plan.discard -->

With the [helper](markdown-files-and-the-helper.md#set-up-the-helper) set up, an AI agent on your computer (such as Claude Code or Codex) can search your bookmarks, list a folder, a smart collection or a place such as Read later, and change your bookmarks for you. It can also read your settings and change most of them; it never sees your AI key and never changes the **Agents** part of Settings. These commands are for agents, so they have no keys and no button.

**Keys**: none.

**Mouse**: none.

Before adding a search website, an agent can run `manicule search-provider list` (MCP: `search_provider_list`) to see your websites and groups, including presets you have turned off.

An agent reaches Manicule in one of three ways, all through the helper:

- **The command line**: the agent runs commands in a terminal, for example `manicule bookmark search --query rust`. Each answer is JSON. `manicule commands --json` lists every command an agent can run, and works with the browser closed.
- **MCP** (a common way for agents to call tools): add `manicule mcp` to your agent's MCP servers. It offers the same commands as tools.
- **A skill file**: `manicule skill` prints a `SKILL.md` that teaches an agent the commands, the exit codes and the rules below. Save it where your agent loads skills.

Manicule must be open in your browser for an agent's commands to answer. With the browser closed, the agent gets "Manicule isn't running — open your browser" and nothing happens. Nothing is queued, and Manicule never opens the browser by itself.

The helper reaches browsers installed the usual way. Browsers installed as a Flatpak or a Snap keep the helper apart from your agent, so agents cannot reach Manicule in them.

**Example**: you ask an agent to find the article you saved about sourdough last spring. It runs the search and gives you the link.

## Choose which browser profile an agent reaches

Each browser profile has its own name for agents, such as "Chrome" or "Chrome 2". With one profile open, agents use it. With several, the agent names one with `--profile <name>`, or you set `MANICULE_PROFILE` for it; otherwise it gets the list of profiles to choose from.

**Keys**: none.

**Mouse**: open Settings, **Agents**. **Profile name** changes this profile's name. Turn off **Reachable by agents** to keep agents out of this profile; they get a refusal, and plans they were waiting on are dropped.

**Example**: you keep work and home bookmarks in two profiles. Name them "Work" and "Home", and tell your agent to use `--profile Work`.

## Approve what an agent wants to delete

When an agent asks to delete bookmarks, or to change more than 25 at once, Manicule does not do it straight away. The agent gets a plan of what would change and a token. It should show you the plan; only when it sends the token back does the change happen. If your bookmarks changed in the meantime, the agent gets a fresh plan instead. A plan expires after 24 hours or when the browser closes, and an agent drops one you turn down with `manicule plan discard <token>`.

By default, replacing your whole library from a file and clearing search learning wait for your click in Manicule even after the agent sends the token. These cannot be undone.

**Keys**: none.

**Mouse**: open Settings, **Agents**, **Require a click in Manicule** to choose which changes wait for your click. Waiting plans show at the top of **Activity** with **Apply** and **Discard**.

**Example**: you ask an agent to delete your old bookmarks about a finished project. It shows you the twelve it found; you say yes, and it sends the token back.

## Undo what an agent did

Every change an agent makes shows in **Activity** with the agent's name, and you can undo reversible changes there. `u` and `Ctrl+Z` undo only your own changes, so they never undo an agent's by surprise. Agents themselves cannot undo or redo. See [See every change in Activity](clean-up.md#see-every-change-in-activity).

**Keys**: `g` then `u` opens Activity; there `j` and `k` move between the buttons and `Enter` presses one.

**Mouse**: open **Places**, then **Tidy up**, and click **Activity**. Point at the change and click **Undo** beside it. An undone change shows **Redo**.

**Example**: an agent renamed a bookmark you liked as it was. Open Activity and click **Undo** on that change.
