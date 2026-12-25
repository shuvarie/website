---
title: Scenes
description: "Named bundles of system prelude, hooks, tool rosters and subagent workers."
group: Configuration
order: 9
---

A *scene* is the agent's mission profile: its system prompts, sub-agent
settings and tool gates.

## Built-in scenes

Four scenes ship in the binary. A scene's built-in fields are the **bottom
layer**: a configured scene of the same name overrides only the fields it
sets.

| Scene | Description | Roster & tools |
| ------- | ------------- | ---------------- |
| **Default** | Plain coding behavior, no scene configured | Full tool roster; the generic `subagent` tool |
| **Advisor** | Advice and planning: inspection and research only, no modifications | Read-only tools; `run_shell` and the edit tools disabled |
| **Reviewer** | Code review: read the code, run checks, report findings without applying them | Read-only tools plus `run_shell`; edit tools disabled |
| **Orchestrator** | Agent orchestration: decompose the task, delegate to subagent workers, verify, integrate | Full tool roster, `tool-concurrency 5`; delegation through the `subagent` tool |

The read-only roster keeps `read_file`, `list_dir`, `grep`, `glob`, `skill`,
`lsp`, `webfetch`, `web_search`, `question` and `todo`; the Reviewer adds
`run_shell` and the Orchestrator keeps everything.

## Declaring a scene

```kdl
scenes {
    default "Plan"  // scene used for new sessions
    scene name="Plan" {
        description "Read and plan before touching code"
        system-prompts { prelude "Think before you act." }
        tools {
            ask-all
            tool "edit_file" { disabled #true }
        }
    }
}
```

Scene fields:

- `description "…"` — free text shown in the picker.
- `system-prompts { … }` — `prelude "…"` replaces the agent preamble,
  `interlude "…"` is injected once when the scene is entered mid-session,
  and `before-each { … }` / `after-each { … }` wrap every message with
  `user-prompt "…"`, `assistant-prompt "…"` and `turn "…"` hooks.
- `tools { … }` — one verb, `enable-all` (default), `ask-all` or
  `disable-all`, plus per-tool overrides: `tool "a" "b" { disabled #true }`
  or `tool "…" { ask #true }`. Under `disable-all`, re-enable a tool with
  `disabled #false` / `enabled #true`.
- `subagents { … }` — `disabled #true` removes the `subagent` tool, so the
  scene spawns nothing; a named child defines a worker entry (see below).
- `ranking { … }` — how the scene ranks the `question` tool's options —
  see [Decisions](/docs/configuration/decisions).
- `tool-concurrency N` — how many tool calls from one assistant message run
  at once. The unset default is parallel (`5`); `0` and `1` both mean
  sequential.
- `thinking #true` — reserved for future use; it round-trips but does
  nothing yet.

### Subagents in a scene

Spawning is generic: one `subagent` tool whose brief the main agent writes
(see [Tools](/docs/configuration/tools#subagent)). A scene's `subagents`
block controls it:

```kdl
scenes {
    scene name="Squad" {
        description "Write, then have a reviewer look"
        tool-concurrency 4
        subagents {
            disabled #true        // removes the subagent tool entirely

            // Named entries are what a `worker "…"` permission check resolves
            // against — its prelude becomes the check's system prompt.
            reviewer {
                description "Check the diff for regressions"
                system-prompts { prelude "You review code for regressions." }
            }
        }
    }
}
```

A worker entry takes `description "…"` (kept for config compatibility),
`toolset "none|read|command|edit"` (default `read`), `disabled`/`enabled`,
`thinking`, `system-prompts` and its own `tools` block. A `worker` check
always runs with no tools and one turn and warns when its entry asks for
tools — it judges, it must not act (see
[Permissions → Decision checks](/docs/configuration/permissions#decision-checks)).

Scenes can also be dropped in as `scene.d/*.kdl` files next to any config
level. Switch scenes live with [`/scene`](/docs/usage/commands), or cycle
through the configured ones with <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>←</kbd>/
<kbd>→</kbd>.

## Mid-session switching

[`/scene`](/docs/usage/commands) can only switch into a scene that defines
a non-empty `system-prompts { interlude """…""" }` — scenes without one are
start-only and dimmed (marked *no interlude*) in the picker. The interlude
is a system prompt injected once, at the top of the outgoing history of the
first request after the switch, marking the transition. The built-in
**Default** scene always carries one, so it can be re-entered at any time.
