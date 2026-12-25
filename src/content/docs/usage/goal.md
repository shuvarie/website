---
title: Goal mode
description: "Give the agent a long-running objective that keeps working across turns."
group: Usage
order: 8
---

`/goal <objective>` gives the current conversation a long-running objective and
lets the agent work on it without prompting turn after turn. The objective is
recorded as the conversation's active goal, sent as a user turn, and from then
on every turn runs under the goal-mode preamble with the `goal` tool offered.

## Starting and ending a goal

```text
/goal make the test suite green and fix the flaky parser test
```

Only one goal is active per conversation. Starting a new `/goal` cancels the
previous active one first.

While a goal is active, a **stop hook** watches for the agent trying to end its
turn: the stop is blocked, the goal's continuation count is bumped, and another
turn starts with a reminder to audit its work and continue. The goal ends only
when:

- the agent calls the `goal` tool with `op: "complete"` — only once every
  deliverable the goal names has been verified against concrete evidence from
  the session (file contents, test or build output, command output), with a
  summary naming that evidence; or
- the agent calls the `goal` tool with `op: "cancel"` — when you explicitly
  ask it to stop or abandon the goal; or
- a new `/goal` replaces it.

`op: "status"` re-reads the active goal and the conversation's goal history
without changing anything. Interrupting the turn (<kbd>Esc</kbd> <kbd>Esc</kbd>)
still cuts it as usual.

## The goal board

A bare `/goal` opens the goal board — a read-only, scrollable view of every
goal in the conversation: each goal's number, status (`Active`, `Completed`,
`Cancelled`), objective, recorded summary, continuation count and elapsed time
while active. The active goal (or the newest one) is selected when the board
opens.

Keys: <kbd>↑</kbd>/<kbd>↓</kbd> or `j`/`k` move, <kbd>Home</kbd>/`g` and
<kbd>End</kbd>/`G` jump to the ends, <kbd>Ctrl</kbd>+<kbd>P</kbd>/<kbd>N</kbd>
move too, and <kbd>Esc</kbd> or `q` closes the board. The sidebar also lists
the conversation's goals while there is at least one, so the active goal stays
visible during a long run.

## What is and is not kept

The goal board lives in the core task's memory and is shared with the `goal`
tool. It is **not persisted**: a conversation loaded from storage starts with
no goals, though the `/goal <objective>` prompt remains in its transcript like
any other user message. Each goal's `goal` tool call records are part of the
session, so the board can be rebuilt by the agent through `op: "status"` while
a goal is active.
