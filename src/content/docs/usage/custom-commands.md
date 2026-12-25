---
title: Custom slash commands
description: "Add your own `/commands` as markdown prompt templates."
group: Usage
order: 9
---

Built-in commands cover the app; custom commands cover your workflow. A
custom command is a directory holding a `command.md`: the directory name is
the slash alias, the frontmatter sets the menu title and an optional model
override, and the body is the prompt template sent to the agent.

## Adding a command

1. Create a directory under `commands/` in the workspace's `.shuvarie/`
   directory (or `~/.config/shuvarie/commands/` for one available in every
   project):

   ```sh
   mkdir -p .shuvarie/commands/commit
   ```

   The directory name is the command name. It must be lowercase letters,
   digits and hyphens (`a-z`, `0-9`, `-`), at most 64 characters, with no
   leading, trailing or consecutive hyphens — the same rules as a skill name.

2. Write `.shuvarie/commands/commit/command.md`:

   ```markdown
   ---
   title: Commit code
   model: anthropic/claude-x
   ---

   Commit {{arguments}} with conventional commits.
   ```

3. Run `/commit tidy the parser` from the prompt, or pick **Commit code** from
   the <kbd>Ctrl+M</kbd> command menu. The command appears in the slash
   autocomplete as you type `/`.

The optional YAML frontmatter accepts two fields:

| Field | Meaning |
| ----- | ------- |
| `title` | Label shown in the command menu; defaults to the directory name |
| `model` | Model override for the turn, as `<provider_kind>/<model>` |

`{{arguments}}` is replaced everywhere it appears in the body by whatever was
typed after the command name. When the placeholder is missing and arguments
were given, the arguments are appended after a blank line; when the command is
run with no arguments, the placeholder is replaced by an empty string.

A `model:` that names a provider **kind** (`anthropic/…`, `openai/…`)
resolves through
[`default-providers`](/docs/configuration/providers#default-providers); the
model id itself may contain slashes. A malformed spec is reported as a
warning and the override does not resolve.

## Where commands live and which one wins

- **Workspace** — `.shuvarie/commands/<name>/command.md` next to the project.
  This is the one that wins when names collide.
- **Global** — `~/.config/shuvarie/commands/<name>/command.md`, available in
  every workspace.

A workspace command shadows a global one of the same name; the duplicate
global command is skipped with a warning. Debug builds read the parallel
`-dev` paths (`./.shuvarie-dev/` and `~/.config/shuvarie-dev/`).

## Name collisions with built-ins

A custom command that collides with a built-in command — or one of its
aliases, like `/exit` — does not replace the built-in. The built-in keeps the
plain alias, and the custom command is invoked as `/custom:<name>`:

```text
/custom:model     runs your "model" custom command
/model            opens the built-in model picker
```

The `custom:` prefix is also accepted for commands that do not collide, so
`/custom:commit` and `/commit` are the same instruction. Custom commands are
re-read by [`/reload`](/docs/usage/commands), and changes are picked up
without restarting the session.

## Differences from skills

Both are markdown, but they are invoked differently. A
[skill](/docs/configuration/skills) is a procedure the model can load on its
own through the `skill` tool; you cast it explicitly with `/skill:<name>`.
A custom command is a prompt template you invoke with `/name [args]`, and it
can pin the turn to a different model with its `model:` frontmatter. If you
want a procedure the agent may reach for unprompted, write a skill; if you
want a short phrase you type yourself, write a custom command.
