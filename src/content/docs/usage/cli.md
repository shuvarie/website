---
title: Command line & the prompt
description: "Invocation flags, headless `shuvarie run`, MCP/provider commands and the input line."
group: Usage
order: 1
---

## Command line

| Invocation | Meaning |
| ------------ | --------- |
| `shuvarie [WORK_DIR]` | Start a new session (optionally in another directory — the session database lives there too) |
| `-c`, `--current` | Resume the most recently updated session |
| `-s`, `--session <UUID>` | Resume a specific session by UUID |
| `--config <FILE>` | Use an explicit config file, bypassing the workspace-config trust scan |
| `--worktree <NAME>` | Run in a linked git worktree instead of the main checkout (see [Worktrees](/docs/usage/worktree)) |
| `shuvarie run <PROMPT>` | Run one prompt headlessly, without the TUI (see below) |
| `shuvarie import <FILE>` | Import a session JSON snapshot and exit |
| `shuvarie export <DEST>` | Export a session to JSON and exit (`-s` picks the session, default the most recent; a directory `DEST` gets an automatic file name) |
| `shuvarie mcp …` | Add, list or remove the MCP servers a config file declares |
| `shuvarie provider scan` | Register every provider whose API-key variable is set in the environment |
| `shuvarie update` | Update the binary to the latest release |
| `-h`, `--help` | Show help |
| `-V`, `--version` | Show version |

`--worktree` is global: it applies to the TUI and to `shuvarie run`, and a
resumed session re-enters the worktree it was recorded in unless `--worktree`
says otherwise.

When you quit, Shuvarie prints the exact command to reopen the session:

```
This session can be reopened with:

  shuvarie -s <session-uuid>
```

## Headless mode

`shuvarie run <PROMPT>` drives the agent with a single prompt and no TUI: it
is the same core, config and permission engine, with the terminal left
alone. The prompt is every word after `run`, joined with spaces.

```sh
shuvarie run fix the failing tests in src/parser
shuvarie -c run --permission-handle allow-all now commit it   # resume a session
shuvarie --worktree topic run "fix the failing tests"         # isolated in a worktree
```

The assistant's reply is streamed to **stdout** as it arrives, so it pipes
into `less`, a file or another program cleanly. Everything else — tool
activity, permission decisions, retries, warnings, the worktree in use and the
resume hint — goes to **stderr**. A run that finishes cleanly (or is
cancelled) exits `0`; a failed turn exits non-zero. `-c`/`--session` resume a
session first, exactly as they do interactively.

| Flag | Meaning |
| ------ | --------- |
| `--permission-handle <MODE>` | How `ask` gates are answered: `allow-ask` (default, allow the single call), `deny-ask` (deny it, cutting the turn) or `allow-all` (allow and remember the scope for the rest of the run) |
| `-t`, `--transient` | Use an in-memory session database, so the run leaves nothing behind (cannot be combined with `-c`/`-s`) |
| `--trust <SPEC>` | The workspace trust this run starts under: `all`, `none`, or a comma-separated list of categories (`contexts,skills,configs`). Without it the recorded decision for the workspace is used, else nothing |

A headless run **never prompts** for workspace trust and never writes
`trusts.kdl`: it takes `--trust`, or the decision already recorded for the
directory. The `question` tool is not offered to the model in this mode, so
it cannot block on a dialog; a stray ask is dismissed with a warning.

## Managing MCP servers from the shell

`shuvarie mcp` edits the `tools { mcp { … } }` section of a config file
without opening the TUI:

```sh
shuvarie mcp list
shuvarie mcp add stdio github --command npx --arg -y --arg @modelcontextprotocol/server-github \
  --env GITHUB_TOKEN='$GITHUB_TOKEN'
shuvarie mcp remove github
```

| Form | Effect |
| ---- | ------ |
| `shuvarie mcp list` | Print the servers the resolved config declares (nothing is connected) |
| `shuvarie mcp add stdio <NAME> --command <CMD> [--arg <ARG>]… [--env NAME=VALUE]… [--no-inherit-env]` | Add a stdio server; `--arg` and `--env` are repeatable and env values may use `$VAR`/`${VAR}` placeholders |
| `shuvarie mcp remove <NAME>` | Remove a server by name |

A mutation writes exactly one file: the `--config` file when given, the
global config under `--global`, else this workspace's local config. `--force`
replaces an existing server with the same name on `add`. See
[Tools & integrations](/docs/configuration/tools#mcp-servers) for the config
shape and runtime behaviour.

## Scanning providers from the shell

`shuvarie provider scan` reads the environment for every API-key variable the
catalog names, lists the unregistered providers whose keys are exported, and —
after confirmation — writes them to `connections.kdl`:

```sh
shuvarie provider scan
shuvarie provider scan --yes     # add without asking
```

Nothing is copied out of your environment: the connection holds the
variable's name (`api-key-env`), not its secret. When stdin is not a terminal
the scan prints what it found and adds nothing unless `--yes` is passed.

## Updating

`shuvarie update` fetches the latest GitHub release, verifies the download
against the release's `SHA256SUMS` and swaps the binary in place — picking
the right build for your platform, including musl. When it finishes,
restart `shuvarie` to use the new version.

## The prompt

- <kbd>Enter</kbd> submits, <kbd>Shift</kbd>+<kbd>Enter</kbd> inserts a
  newline.
- A leading `!` runs the rest of the line as a **local shell command**
  instead of prompting the agent (bash mode).
- A leading `/` or `:` starts a **slash command**
  ([list](/docs/usage/commands)). Matching is case-insensitive; type the
  trigger twice (`//` or `::`) to send a literal slash/colon. An autocomplete
  menu appears as you type.
- A submitted slash command that matches a
  [custom command](/docs/usage/custom-commands) expands its prompt template
  and sends it (with its `model:` override, when set). Custom commands that
  collide with a built-in are reached as `/custom:<name>`.
- A submit that opens with `/` or `:` but matches no built-in, custom or
  skill command is held back as a likely typo, with the prompt
  *“This might be an invalid slash command”*: <kbd>Enter</kbd> sends it as
  plain text anyway, <kbd>Esc</kbd> hands it back to the composer to keep
  editing.
- `/skill:<name> [args]` expands a
  [skill](/docs/configuration/skills) into its stored prompt and sends it.
- [`/attach [dir]`](/docs/usage/commands) fuzzy-finds a file and attaches it
  to the next prompt: documents are converted, images ride along as multimodal
  parts (see [Attachments](/docs/configuration/attachments)). What you picked
  shows above the input as a **pending strip** — attachments are structural,
  never text in the composer — and [`/manage-attachments`](/docs/usage/commands)
  adds, reorders and removes them. A file dragged onto the terminal arrives as
  an attachment too, and <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> (or
  <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>) pastes an image straight off
  the system clipboard.
- <kbd>Tab</kbd> moves focus into the chat; see
  [Keybindings](/docs/usage/keybindings#chat-focus). With the chat focused,
  `/` starts a live search over the transcript.

## Unstaged changes

In a git worktree with work that is not staged, a submitted prompt is **held**
and the worktree is reported first — the turn would otherwise run against
uncommitted work:

| Key | Action |
| ----- | -------- |
| `s` | Run `git add --all`, then send |
| `c` | Send anyway, leaving the worktree alone |
| <kbd>Esc</kbd> | Cancel: the draft goes back to the composer |

Only the unstaged half of `git status` is listed (tracked files whose worktree
copy changed or vanished, plus untracked paths), so work you already staged is
not what the prompt is about. It never fires mid-turn — while the agent is busy
a submit steers it instead — and a workspace that is not a git worktree has
nothing to warn about.
