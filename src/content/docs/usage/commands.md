---
title: Slash commands
description: "Every `/command`, when it appears, and what it opens."
group: Usage
order: 2
---

| Command | Menu label | Description |
| --------- | ----------- | ------------- |
| `/model` | Select model | Pick the active model |
| `/provider` | Add provider | Add a new LLM provider |
| `/scan-providers` | Scan providers | Register every provider whose API-key variable is set |
| `/decision-provider` | Decision provider | Add or edit a decision-model connection |
| `/attach` | Attach files | Fuzzy-find a file to attach; optional directory (`/attach <dir>`) |
| `/manage-attachments` | Manage attachments | Add, reorder, or remove pending attachments |
| `/sessions` | Switch session | Resume or delete past sessions |
| `/new` | New session | Start a fresh conversation |
| `/newtab` | New tab | Run another agent in its own workspace (`/newtab <path>`) |
| `/worktree` | Worktree | Show the tab's git worktree, apply its changes to main, or open a tab in another worktree (`/worktree [status \| apply \| <name>]`) |
| `/closetab` | Close tab | Stop this tab's agent and close it |
| `/tree` | Session tree | Walk the tree, fork from a node |
| `/todo` | Todos | Show the session's current todo chapter |
| `/scene` | Switch scene | Pick the scene the agent runs under (`/scene <name>`) |
| `/variant` | Select variant | Pick the model's reasoning effort (`/variant HIGH`) |
| `/theme` | Theme | Pick the TUI theme, with live previews (`/theme <name>`) |
| `/peak-table` | Peak periods | Show the model's peak/off-peak windows; `t` switches timezone |
| `/codemode` | Code Mode | Offer the Rhai scripting tool, and how it presents the roster |
| `/settings` | Settings | Edit the global and local config layers; <kbd>Ctrl</kbd>+<kbd>S</kbd> saves |
| `/title` | Edit title | Rename the current session (`/title My title`) |
| `/gen-title` | Generate title | Draft the session title with the LLM |
| `/export` | Export session | Write the session to a JSON file (optional path) |
| `/undo` | Undo last turn | Fork before the last prompt |
| `/replay` | Replay last turn | Fork and re-run the last turn |
| `/compact` | Compact context | Summarize older history; optional focus instruction |
| `/uncompact` | Uncompact context | Undo the newest compaction; the full history comes back |
| `/btw` | Side question | Ask a side question without interrupting the main turn; never saved (`/btw <question>`) |
| `/goal` | Goal | Run an objective autonomously until verified complete; bare `/goal` shows the goals |
| `/reload` | Reload skills | Re-discover skills and commands without a restart |
| `/mcp` | MCP servers | Show MCP server connection states |
| `/mcp-reconnect` | Reconnect MCP | Reconnect an MCP server (`/mcp-reconnect <server>`) |
| `/sidebar` | Toggle sidebar | Collapse or expand the sidebar |
| `/search` | Search chat | Highlight text in the chat live (`/search <text>`) |
| `/assisted-by` | Assisted by | Show the session's `Assisted-By:` trailer; <kbd>Enter</kbd> copies it |
| `/images` | View images | Browse the session's attached images in a gallery |
| `/clearerr` | Clear error | Dismiss the error shown in the hint bar |
| `/screensaver` | Screensaver | Play the welcome animation fullscreen; any key dismisses it |
| `/quit` | Quit | Exit the program (alias: `/exit`) |

Some commands only appear when they apply: `/undo` and `/replay` need
messages in the chat; `/compact` needs messages and no reply streaming;
`/uncompact` needs a compaction to undo; `/tree`, `/title`, `/gen-title` and
`/export` need an active session (`/gen-title` also needs a first prompt);
`/scene` is hidden while a reply is streaming; `/images` appears once the
session has images; and `/peak-table` needs a model whose catalog entry bills
on a peak/off-peak schedule.

`/attach` opens the attachment finder on the workspace (or on the directory you
named) — see [Attachments](/docs/configuration/attachments). `/manage-attachments`
opens one dialog over the composer's pending strip: `a` adds another file
through the same finder, <kbd>Delete</kbd> (or <kbd>Ctrl</kbd>+<kbd>X</kbd>)
removes the selected one, and <kbd>Ctrl</kbd>+<kbd>↑</kbd>/<kbd>↓</kbd> shifts
it in the send order. `/newtab [path]` and `/closetab` manage
[tabs](/docs/usage/tabs); the last tab stays open — `/quit` exits.

`/todo` opens a read-only popup of the list the agent keeps for the session
with its `todo` tool (see [Tools](/docs/configuration/tools#todo)). Todos are
grouped into chapters, and the popup shows the current one; running the
command again takes a fresh snapshot. <kbd>↑</kbd>/<kbd>↓</kbd> or `j`/`k`
walk the list, <kbd>Home</kbd>/`g` and <kbd>End</kbd>/`G` jump to the ends,
and <kbd>Esc</kbd> or `q` closes it. `/screensaver` plays the onboarding
animation fullscreen over a live session until a key is pressed
(<kbd>Ctrl+C</kbd> still asks to quit).

`/peak-table` lists the active model's peak windows for the day — and the
exempt day classes the schedule skips — in the schedule's own timezone, UTC
or your local time; `t` cycles the clock, <kbd>Esc</kbd> or `q` closes it.
Typing it for a model without a schedule says so instead of opening an empty
table.

`/codemode` opens the overlay that edits the three switches worth changing
mid-session — **Offered** (`on`, `auto`, `off`), **Roster** (`declared`,
`declare-builtin`, `only`) and **Keep state** — and reports the limits a
script runs under; a change is written back to your config file. The limits
themselves (timeout, operation and call caps, inline budget) stay in
`shuvarie.kdl` — see [Code Mode](/docs/configuration/codemode).

`/settings` opens a two-tab overlay over the **global** and **local** config
layers. Edits are staged in the overlay and written when you press
<kbd>Ctrl</kbd>+<kbd>S</kbd>; closing with <kbd>Esc</kbd> discards the draft.
A field set back to its default is sent as a reset, so the core removes it
from the file instead of writing an explicit default. The local tab writes
the workspace's own config layer and is read-only when an explicit `--config`
file replaces the chain or the workspace's **Configs** trust category is
denied; the overlay explains why instead of attempting a save. Keys:
<kbd>Tab</kbd>/<kbd>→</kbd> and <kbd>Shift</kbd>+<kbd>Tab</kbd>/<kbd>←</kbd>
switch layers, <kbd>↑</kbd>/<kbd>↓</kbd> or `j`/`k` walk the settings,
<kbd>Enter</kbd>/<kbd>Space</kbd> changes a value, `r` or <kbd>Delete</kbd>
resets it to the default, and <kbd>Ctrl</kbd>+<kbd>S</kbd> saves.

`/worktree` manages linked git worktrees for the current tab. With no
argument (or `status`) it reports the active tab's worktree, branch and
project root; `/worktree apply` applies that worktree's changes back to the
main checkout; `/worktree <name>` opens a new tab in the named worktree,
creating it on branch `shuvarie/<name>` at `HEAD` when it does not exist and
reusing it when it does. See [Worktrees](/docs/usage/worktree).

`/goal <objective>` starts goal mode: the objective becomes the conversation's
active goal and is sent as a user turn, and the stop hook keeps starting new
turns until the agent closes the goal with the `goal` tool. A bare `/goal`
opens the goal board — each goal's status, objective and recorded evidence —
without changing anything. See [Goal mode](/docs/usage/goal).

`/btw <question>` asks a side question in a detached fork of the conversation:
the main turn keeps running, nothing from the fork is persisted, and the answer
arrives in its own tab. <kbd>Esc</kbd> stops a running side question or closes
the finished one.

`/scan-providers` reads the environment for the API-key variables the catalog
names and offers every provider whose key is already there; only what you
confirm is written, and nothing is copied out of your environment — the
connection holds the variable's name, not its secret. `shuvarie provider scan`
does the same from the shell (`-y`/`--yes` skips the question).

`/clearerr` dismisses the error shown in the hint bar. `/compact` summarizes
older history on demand; `/uncompact` undoes the newest compaction, bringing
the full history back — the transcript is never rewritten, so it is a pointer
write. `/quit` — also spelled `/exit` — exits the program; with an agent
still running or more than one tab open it asks for confirmation first.

<kbd>Ctrl+M</kbd> opens the same commands as a searchable menu.

## Custom commands

Commands are also plain files. A directory holding `command.md` under
`commands/` becomes a slash command of the same name — see
[Custom slash commands](/docs/usage/custom-commands) for how to write one.
