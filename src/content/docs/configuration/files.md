---
title: Configuration files
description: "Where `shuvarie.kdl`, `connections.kdl`, `themes.d` and friends live."
group: Configuration
order: 1
---

## File locations

| File | Path | Notes |
| ------ | ------ | ------- |
| Global config | `~/.config/shuvarie/config.kdl` | Always loaded |
| Workspace config | `./shuvarie.kdl`, then `./.shuvarie/config.kdl` | Loaded only when the workspace trust grants the **Configs** category |
| Explicit config | `--config <FILE>` | Loads exactly this file; a missing file is an error |
| Connections | `~/.config/shuvarie/connections.kdl` | Providers, API keys and decision-model connections — keep it private |
| Trust records | `~/.config/shuvarie/trusts.kdl` | Written by the trust prompt |
| Global session store | `~/.local/share/shuvarie/data.db` (with `session-dir.kdl`) | Sessions for every workspace, with `db { global-store #true }` |
| Custom commands | `commands/<name>/command.md` in the workspace `.shuvarie/` dir or the global config dir | One directory per command; workspace copies win — see [Custom slash commands](/docs/usage/custom-commands) |
| Drop-in dirs | `scene.d/`, `themes.d/` next to each config level | Every sorted `*.kdl` file is loaded; broken files are skipped with a warning |

Debug builds keep a parallel hall — `~/.config/shuvarie-dev/`,
`./.shuvarie-dev/`, `shuvarie-dev.kdl` — that never shares with a release
build.

Each [tab](/docs/usage/tabs) opens the store for *its* workspace: with the
global store that is one connection per tab, each tracking its own directory,
while the shared `connections.kdl` and `ui` prefs stay the user's.

## Precedence

For each top-level section, the highest layer that defines it wins wholesale
(`./shuvarie.kdl` → `./.shuvarie/config.kdl` → global). Exceptions:
`lsp.servers` and `registries` merge key-by-key, `permissions` rule lists
stack (the built-in baseline sits deepest), `keys` takes the highest layer
wholesale, and `scenes`/`themes` merge field-wise per name. Defining the same
scene or theme name twice within one layer loads neither copy. Unknown
sections are ignored; duplicate keys are an error.

## Accepted sections

`ui`, `db`, `embedding`, `agent`, `assisted-by`, `attachments`, `lsp`, `skills`,
`default-providers`, `context`, `shell`, `registries`, `tools`, `codemode`,
`permissions`, `decisions`, `ranking`, `scenes`, `themes`, `retry`, `keys` —
each is covered on a subsection page: [Interface](/docs/configuration/ui),
[Agent & context](/docs/configuration/agent),
[Assisted-By](/docs/configuration/assisted-by),
[Skills](/docs/configuration/skills),
[Tools & integrations](/docs/configuration/tools),
[Code Mode](/docs/configuration/codemode),
[Attachments](/docs/configuration/attachments),
[Providers & models](/docs/configuration/providers),
[Scenes](/docs/configuration/scenes),
[Permissions](/docs/configuration/permissions),
[Decisions](/docs/configuration/decisions) and
[Key bindings](/docs/configuration/keys).

## Turning a section on or off

An `enabled`/`disabled` node is a toggle that takes an **optional boolean
argument**: `disabled #true` turns the feature off, `enabled #true` turns it
back on, and a bare `disabled`/`enabled` keeps the block's default (it is a
no-op). A few sections are off by default — `decisions` and `ranking` are the
notable ones — and opt in with `enabled #true`. The lone exception is the
title `auto-gen` node, a true bare switch: its presence alone turns it on.
