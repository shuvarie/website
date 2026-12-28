---
title: Tools & integrations
description: "The tool roster, subagents, MCP servers, stdio commands and concurrency."
group: Configuration
order: 5
---

## The roster

A turn offers the model the scene's enabled tools out of:

| Tool | Purpose |
| ---- | ------- |
| `read_file` | Read text files by line window; documents and images too — see [Attachments](/docs/configuration/attachments) |
| `write_file` | Create or overwrite a file (`mode="create"` refuses an existing file) |
| `edit_file` | Replace exact spans in a file |
| `apply_patch` | Apply a multi-file patch envelope |
| `delete_file` | Delete a file |
| `run_shell` | Run a shell command through the configured shell; every child gets its own pseudo-terminal, so GPG loopback passphrase prompts surface as a dialog |
| `list_dir` | One directory's entries |
| `grep` | Regex content search |
| `glob` | Glob pattern file search |
| `web_search` | Web search (DuckDuckGo Lite by default) |
| `webfetch` | Fetch a URL as markdown, text or HTML |
| `skill` | Load a skill's `SKILL.md` |
| `lsp` | Manage / query language servers |
| `question` | Ask the user a structured question (dropped in headless mode) |
| `todo` | The session's todo chapters |
| `subagent` | Spawn subagents (see below) |
| `goal` | Offered only while a [goal](/docs/usage/goal) is active |
| `codemode` | The Rhai scripting tool, offered by default — see [Code Mode](/docs/configuration/codemode) |

Custom stdio tools and MCP tools join the roster under their own names (see
below).

## tools

The `web-search` tool (exposed to the model as `web_search`) works out of
the box: the default backend is **DuckDuckGo Lite**, a JavaScript-free
results page read with the `to_markdown` response kind — no API key needed.
Point it at your own endpoint with the `url` + `type` pair (both or neither:
`url` alone is an error), or switch it off with `disabled #true`:

```kdl
tools {
    web-search {
        // disabled                               // add #true to remove the tool
        url "https://ollama.com/api/web_search"   // required together with type
        type "ollama"                             // or "to_markdown" (fetch page → markdown)
        headers { Authorization "Bearer $MY_TOKEN" }  // $VAR / ${VAR} expand from the environment
        params type="body-json" {         // or type="query" for GET parameters
            query as="query"              // tool argument → remote parameter name
        }
    }
}
```

Default `params` when omitted: `ollama` ⇒ POST body with `query as="query"`;
`to_markdown` ⇒ GET query with `query as="q"` (the DuckDuckGo default).

`read_file` reads documents and images too — see
[Attachments](/docs/configuration/attachments) for the formats and limits.

## Search tools

The agent finds files three ways, all through one shared directory walk:

| Tool | Use it when |
| ------ | ------------- |
| `glob` | You already know the pattern (`*.rs`, `src/**/*.ts`; a bare `*` crosses directories) |
| `grep` | You know the text (`path:line: content`, capped, Rust regex) |
| `list_dir` | You want one directory's entries, nothing more |

All three resolve `path` against the workspace root, honour `.gitignore`
inside repositories, and skip hidden files and directories (unless `path`
names one explicitly). Results are capped: 100 file paths for `glob` (with a
truncation note when more matched) and 200 matching lines for `grep` (or
`max_results`, passed by the caller). Every call walks the tree fresh, so a
file created between two calls is seen by the second one.

`webfetch` fetches a URL and returns it as markdown (default), text or HTML;
non-HTML content is returned as-is and a Cloudflare challenge on a browser
user agent is retried as `shuvarie`.

## todo

The `todo` tool is the agent's own scratchpad for a session. Todos are grouped
into **chapters** — one list per phase of work — and the tool's operations are
`add`, `update`, `remove`, `list`, `new`, `switch`, `rename` and `chapters`:

- A session starts on an empty, untitled chapter 1. `new` (title) names it
  when it is still empty, and otherwise starts a fresh chapter and makes it
  current, keeping the old list as a previous chapter; `switch` makes an
  earlier chapter current again; `rename` retitles the current chapter;
  `chapters` lists every chapter with its counts.
- `add`, `update` (by id), `remove` (by id) and `list` act on the current
  chapter only. Item ids come from one session-wide counter, so they stay
  unique across chapters.
- Operations can be batched: pass an `items` array of per-op objects, applied
  in order; the whole call fails atomically if any op is invalid.

Statuses are `pending`, `in_progress` and `done`. The current chapter is
surfaced in the chat pane, the sidebar and the
[`/todo`](/docs/usage/commands) popup. The list is *derived* state — never
stored on its own, but replayed from the session's `todo` tool calls, so undo,
reload and resume all land on the right chapters. Scenes can drop the tool
with `tool "todo" { disabled #true }` like any other.

## subagent

`subagent` is one generic tool: the main agent writes a complete brief plus a
short `title`, and each spawn runs a fresh conversation with the subagent
preamble and the scene's working tools (reads, edits, search, shell — minus
`question`, `todo` and `subagent` itself, so subagents never spawn their own).
Several spawns in one assistant reply run at the same time.

```json
{
  "instruction": "Find where sessions are persisted and report the file and functions.",
  "title": "Find the config loader",
  "worktree": "share"
}
```

| Parameter | Meaning |
| --------- | --------- |
| `instruction` | Required. The complete, self-contained brief: goal, context, constraints, and what to report back |
| `title` | Required. A short title (a few words) naming the spawn in the UI |
| `worktree` | `share` (default) runs it in your workspace; `fork` isolates the spawn in its own git worktree forked from your current state — its changes are applied back automatically when it finishes, and kept in the worktree on conflict (see [Worktrees](/docs/usage/worktree)) |

Each spawn is a single block on the chat named by its title; its own
conversation opens in a right-hand drawer (`Ctrl+O`, <kbd>Enter</kbd> on a
focused block, or a click; `Esc` closes it). The Orchestrator scene's prelude
tells the main agent how to brief, batch and verify subagents; a scene can
remove the tool with `subagents { disabled #true }`.

## Custom stdio tools

`tool name="…"` defines your own tool: every call spawns a fresh process
running `cmd`, with `{{param}}` placeholders in the argv replaced by the
call's arguments. The `params` you declare form the tool's JSON input
schema; `input "json"` additionally pipes the resolved arguments to the
child's stdin; `envs` (values may expand `$VAR`) and `timeout` (seconds, at
least 1) round it off. Names starting with `mcp__` are reserved:

```kdl
tools {
    tool name="deploy" {
        description "Deploy the current branch"
        cmd "./scripts/deploy.sh" "{{target}}"
        params {
            param "target" type="string" required=#true description="Where to deploy"
        }
        envs { env "DEPLOY_TOKEN" "$DEPLOY_TOKEN" }  // inherit=#true by default
        timeout 120
    }
}
```

## MCP servers

`mcp` connects [Model Context Protocol](https://modelcontextprotocol.io)
servers over stdio (a spawned child process) or streamable HTTP. Server
names are unique across both transports, and every tool a server exposes
becomes an agent tool named `mcp__<server>__<tool>`:

```kdl
tools {
    mcp {
        stdio name="github" {
            command "npx"
            args "-y" "@modelcontextprotocol/server-github"
            envs { env "GITHUB_TOKEN" "$GITHUB_TOKEN" }  // inherit=#true by default
        }
        http name="remote" {
            url "https://mcp.example.com/mcp"
            headers { Authorization "Bearer $MCP_TOKEN" }  // values expand $VAR
        }
    }
}
```

Servers connect lazily, and their tools are gated like the stdio tools:
every call asks in the TUI by default (grantable by name for the session —
see [permissions](/docs/configuration/permissions)).
[`/mcp`](/docs/usage/commands) lists server states,
`/mcp-reconnect <server>` reconnects one, and the sidebar marks each server
✓ / ○ / ✗.

The same declarations can be managed from the shell with
[`shuvarie mcp`](/docs/usage/cli#managing-mcp-servers-from-the-shell)
(`list`, `add stdio`, `remove`).

Every tool on this page is also reachable from a script: with
[Code Mode](/docs/configuration/codemode) on (the default) configured
`tool` entries and MCP tools leave the model's roster and are called from
Rhai instead (`mcp::<server>::<tool>`), which is what keeps a large MCP
roster out of the context window.

## shell

```kdl
shell {
    path "/usr/bin/zsh"  // executable for run_shell; absolute, relative, or PATH lookup
}
```

## lsp

```kdl
lsp {
    disabled #true      // add #true to switch the LSP tools off (bare form is a no-op)
    servers {
        rust {
            command "rust-analyzer" "..."   // language server command
            extensions "rs"                  // file extensions it serves
            no-auto-start #true              // opt-in only
            root-markers "Cargo.toml"        // files marking a project root
        }
    }
}
```

All fields are optional; the server name is the language it serves.
`lsp.servers` merges key-by-key across config layers. The tool itself takes
`list` (running servers, or every configured one with `all #true`), `start`,
`stop`, `restart` and `analyze`; the `list` filter is a fuzzy substring match
against the server name and its language.
