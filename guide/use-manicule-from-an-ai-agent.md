# Use Manicule from an AI agent

Back to the [guide](README.md).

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

Some changes wait for your own click in Manicule even after the agent sends the token: emptying the trash, replacing your whole library from a file, and clearing search learning. These cannot be undone.

**Keys**: none.

**Mouse**: open Settings, **Agents**, **Require a click in Manicule** to choose which changes wait for your click. Waiting plans show at the top of **Activity** with **Apply** and **Discard**.

**Example**: you ask an agent to delete your old bookmarks about a finished project. It shows you the twelve it found; you say yes, and it sends the token back.

## Undo what an agent did

Every change an agent makes shows in **Activity** with the agent's name, and you undo it there. `u` and `Ctrl+Z` undo only your own changes, so they never undo an agent's by surprise. Agents themselves cannot undo or redo. See [See every change in Activity](clean-up.md#see-every-change-in-activity).

**Keys**: `g` then `u` opens Activity; there `j` and `k` move between the buttons and `Enter` presses one.

**Mouse**: open **Places**, then **Tidy up**, and click **Activity**. Point at the change and click **Undo** beside it. An undone change shows **Redo**.

**Example**: an agent renamed a bookmark you liked as it was. Open Activity and click **Undo** on that change.
