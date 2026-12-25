---
title: Worktree isolation
description: "Run an agent in a linked git worktree, then apply its changes back."
group: Usage
order: 7
---

When the workspace is a git repository, an agent can run in a linked worktree
instead of the main checkout: its own working tree, index and `HEAD`, sharing
the object store and refs with the repository. Two agents can then work on
the same repository without stepping on each other's edits.

## Starting in a worktree

`--worktree <name>` is a global flag and works for both the TUI and headless
`run`:

```sh
shuvarie --worktree topic
shuvarie --worktree topic run "fix the failing tests"
```

A worktree named `topic` is resolved in this order:

1. A managed worktree already at `.git/shuvarie/worktrees/topic`.
2. A branch named `topic` or `shuvarie/<topic>` checked out somewhere — the
   existing worktree is reused.
3. A worktree whose checkout directory is named `topic`.
4. The main worktree itself, when the name matches it (`main`, its branch or
   its directory name).
5. Otherwise it is **created** under `.git/shuvarie/worktrees/<name>` on a new
   branch `shuvarie/<name>` at `HEAD`.

Names must be usable as a path component: slashes and other unsafe characters
are folded to `-`. A project that lives in a subdirectory of the repository
keeps the same relative layout in its worktree, so the agent runs in the
matching subdirectory of the checkout.

Sessions remember the worktree they ran in, so `shuvarie -s <id>` re-enters it
unless `--worktree` says otherwise.

## `/worktree`

Inside the TUI, [`/worktree`](/docs/usage/commands) manages the active tab's
worktree:

| Form | Effect |
| ---- | ------ |
| `/worktree` or `/worktree status` | Show the tab's worktree name, branch, checkout and project root |
| `/worktree <name>` | Open a new tab whose agent runs in the named worktree (create or reuse it) |
| `/worktree apply` | Apply the worktree's changes back to the main checkout |

A tab opened in the main worktree has nothing to apply — `/worktree apply`
says so instead of failing silently.

## Applying changes back

`/worktree apply` commits whatever the worktree changed (using a fallback
identity when the repository has no `user.name`/`user.email` configured),
computes the binary diff from the merge base with the main checkout, and
applies it to the main checkout's working tree — first as a plain
`git apply`, then as a three-way apply when the plain one does not land
cleanly. On overlap the three-way apply leaves conflict markers for you to
resolve.

Applying again with no new worktree edits is a no-op, and so is a worktree
with no changes. The worktree itself is left in place.

## Isolated subagents

The `subagent` tool takes an optional `worktree` parameter:

- `share` (default) — the subagent works in the caller's workspace.
- `fork` — the subagent gets its own linked worktree and branch
  (`shuvarie/subagent-<label>`), forked from a snapshot of the caller's
  **current** state: tracked changes, deletions and untracked non-ignored
  files are captured in a snapshot commit, so the child starts clean and its
  own edits are exactly `snapshot..final`.

A fork that finishes normally has its changes applied back to the caller's
working tree automatically; the worktree and its branch are removed when the
apply succeeds. If the spawn failed, made no changes or the patch conflicts,
the worktree and branch are kept and the result says where — a conflict is
never lost.
