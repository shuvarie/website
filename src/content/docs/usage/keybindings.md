---
title: Keybindings
description: "Global, chat-focus, editing, streaming, scrolling and popup controls."
group: Usage
order: 3
---

On macOS builds, shortcut hints use Apple's symbols (`⌃` Control, `⌥` Option,
`⇧` Shift) for the same Ctrl/Alt bindings. Main-screen shortcuts are
remappable under [`keys { … }`](/docs/configuration/keys); the names in the
tables below are the actions' config names where they differ from the chord.

## Global

| Key | Action |
| ----- | -------- |
| <kbd>Ctrl+C</kbd> | Context-sensitive: copy the selection → clear the input draft → ask to quit (a lone idle tab quits at once) |
| <kbd>Ctrl+X</kbd> | Cut the selection |
| <kbd>Ctrl+M</kbd> | Open the command menu |
| <kbd>Ctrl+R</kbd> | Search your prompt history |
| <kbd>Ctrl+T</kbd> | Cycle the reasoning-effort variant (<kbd>Ctrl+Shift+T</kbd> too) |
| <kbd>Ctrl+W</kbd> | Toggle the sidebar |
| <kbd>Ctrl+O</kbd> | Open the focused block's subagent drawer, or the newest subagent/tool block's |
| <kbd>Alt</kbd>+<kbd>↑</kbd> | Recall the latest steered prompt; add <kbd>Shift</kbd> to walk the stack |
| <kbd>Ctrl+Shift+V</kbd> | Paste an image off the system clipboard as an attachment (also <kbd>Alt+Shift+V</kbd>) |
| <kbd>Ctrl+Alt+←</kbd> / <kbd>Ctrl+Alt+→</kbd> | Previous / next configured scene (`scene-prev` / `scene-next`) |

## Tabs

| Key | Action |
| ----- | -------- |
| <kbd>Alt</kbd>+<kbd>←</kbd> / <kbd>Alt</kbd>+<kbd>→</kbd> | Previous / next tab, wrapping at the ends |
| <kbd>Ctrl</kbd>+<kbd>1</kbd> … <kbd>Ctrl</kbd>+<kbd>9</kbd> | Jump to that position in the strip |

All of these are bound only while there is more than one tab, so a single-tab
session keeps every chord the composer had before tabs existed — including
<kbd>Alt</kbd>+<kbd>←</kbd>/<kbd>→</kbd>, which then still move by word. See
[Tabs](/docs/usage/tabs).

## Chat focus

<kbd>Tab</kbd> (or <kbd>Shift</kbd>+<kbd>Tab</kbd>) from the composer moves
keyboard focus into the chat, onto its newest block; the focused block is
marked with a vertical bar. Focus stays there until you return to the
composer.

| Key | Action |
| ----- | -------- |
| <kbd>↑</kbd> / <kbd>↓</kbd>, `k` / `j` | Previous / next block |
| `g` / `G` | First / last block |
| <kbd>Enter</kbd> | Toggle the focused block: a subagent block opens its drawer, a tool block expands or collapses |
| <kbd>/</kbd> | Enter chat search — type to highlight matches live |
| <kbd>PageUp</kbd> / <kbd>PageDown</kbd> | Scroll a page |
| <kbd>Esc</kbd>, <kbd>Tab</kbd>, <kbd>Shift</kbd>+<kbd>Tab</kbd> | Return focus to the composer |

The subagent drawer is modal over the chat and composer: <kbd>Esc</kbd> or
<kbd>Ctrl</kbd>+<kbd>O</kbd> closes it, <kbd>↑</kbd>/<kbd>↓</kbd> or `j`/`k`
scroll it, `g`/`G` jump to its ends, and <kbd>PageUp</kbd>/<kbd>PageDown</kbd>
or the scroll half-page chords walk it.

## Editing

Standard Emacs keys in the input box: <kbd>Ctrl+B</kbd>/<kbd>F</kbd> move by
character, <kbd>Alt+B</kbd>/<kbd>F</kbd> by word, <kbd>Ctrl+A</kbd>/<kbd>E</kbd>
go to line start/end, <kbd>Ctrl+D</kbd>/<kbd>H</kbd>/<kbd>K</kbd>/<kbd>U</kbd>
delete or kill text. <kbd>Shift</kbd>+arrows/<kbd>Home</kbd>/<kbd>End</kbd>
select text for copy/cut.

<kbd>Up</kbd>/<kbd>Ctrl+P</kbd> recalls previously sent prompts and stashed
drafts (when the cursor is on the first row); <kbd>Down</kbd>/<kbd>Ctrl+N</kbd>
walks back down.

## Scrolling the chat

| Key | Action |
| ----- | -------- |
| <kbd>Up</kbd>/<kbd>Down</kbd> | Scroll one row (with a single-line input) |
| <kbd>Ctrl+P</kbd> / <kbd>Ctrl+N</kbd> | Scroll up / down (recalls prompt history first while the composer holds entries) |
| <kbd>Alt+V</kbd> / <kbd>Ctrl+U</kbd> | Half-page up (`scroll-half-up`) |
| <kbd>Ctrl+V</kbd> / <kbd>Ctrl+D</kbd> | Half-page down (`scroll-half-down`) |
| <kbd>Ctrl+B</kbd> / <kbd>Ctrl+F</kbd> | Full page up / down (`scroll-page-up` / `scroll-page-down`) |
| Wheel | Scroll three rows per tick |

`j`/`k` do not scroll the chat; they step between blocks when the chat has
focus, and still work inside list popups (the scene, variant, theme, tree,
goal and settings pickers, and the trust prompt).

## During a reply

- <kbd>Esc</kbd> <kbd>Esc</kbd> (twice, within half a second) interrupts a
  streaming reply.
- <kbd>Ctrl+O</kbd> expands or collapses the last tool call, or opens the
  focused/newest subagent drawer.
- <kbd>Alt</kbd>+<kbd>↑</kbd> recalls prompts you "steered" while the agent
  was busy; add <kbd>Shift</kbd> to walk the stacked history.

When several tool calls from one message exceed the scene's
[`tool-concurrency`](/docs/configuration/scenes#declaring-a-scene) (default
`5`), the ones whose turn has not come yet are shown *queued*: the block holds
a still `◇` where a running one spins and its meta row reads `Queued 4.5s`,
then swaps to the spinner and `Elapsed …` when it starts.

## After a turn

Every finished reply closes with a dimmed footer — the wall-clock time the
turn took and the model code that served it, under the scene it ran under,
e.g. `Took 12.4s · anthropic/claude-sonnet-4-5 (plan)`. The footer is stored
with the session, so it is still there when you resume; a turn that knows
only one of the two shows just that one, and imported or older turns may
show none.

A turn's end is also announced if you asked for it: Shuvarie sends a desktop
notification through the terminal (OSC 9) by default, and plays a sound by
default too. So do the two prompts that park the turn on you — a permission
ask and a question — which is the point of the notification when you have
stepped away. See [`ui.notify`](/docs/configuration/ui#notify).

## Popups

| Popup | Keys |
| ------- | ------ |
| Permission ask | <kbd>Enter</kbd>/`y`/`a` allow, `s` allow for the session, `d` allow everything in the asked file's directory for the session (path asks only), <kbd>Esc</kbd>/`n` deny |
| Question | <kbd>↑</kbd>/<kbd>↓</kbd> move, <kbd>←</kbd>/<kbd>→</kbd>/<kbd>Tab</kbd> switch question, <kbd>Enter</kbd> toggle an option, `1`–`9` pick one, <kbd>Esc</kbd> dismiss — mid-stream it also interrupts the turn |
| GPG passphrase | Type the passphrase (<kbd>Enter</kbd> submits, <kbd>Esc</kbd> cancels); a rejected passphrase re-prompts up to 3 attempts |
| Todo list | <kbd>↑</kbd>/<kbd>↓</kbd> or `j`/`k` move, <kbd>Home</kbd>/`g` and <kbd>End</kbd>/`G` jump to the ends, <kbd>Esc</kbd>/`q` close |
| Goal board | <kbd>↑</kbd>/<kbd>↓</kbd> or `j`/`k` move, <kbd>Home</kbd>/`g` and <kbd>End</kbd>/`G` jump to the ends, <kbd>Ctrl+P</kbd>/<kbd>Ctrl+N</kbd> move, <kbd>Esc</kbd>/`q` close |
| Peak table | `t` switch the time columns between the schedule's zone, UTC and local time, <kbd>Esc</kbd>/`q` close |
| Code Mode overlay | <kbd>↑</kbd>/<kbd>↓</kbd> (<kbd>Ctrl+P</kbd>/<kbd>Ctrl+N</kbd>) walk, <kbd>Enter</kbd>/<kbd>Space</kbd> change a switch, <kbd>Esc</kbd> close |
| Settings overlay | <kbd>Tab</kbd>/<kbd>→</kbd> and <kbd>Shift</kbd>+<kbd>Tab</kbd>/<kbd>←</kbd> switch layer, <kbd>↑</kbd>/<kbd>↓</kbd> (`j`/`k`) walk, <kbd>Enter</kbd>/<kbd>Space</kbd> change, `r`/<kbd>Delete</kbd> reset, <kbd>Ctrl+S</kbd> save, <kbd>Esc</kbd> close/discard |
| Provider scan | <kbd>Enter</kbd>/`y` add the listed providers, <kbd>Esc</kbd>/`n` cancel |
| Confirm quit | <kbd>Enter</kbd>/<kbd>Ctrl+C</kbd>/`y` quit, <kbd>Esc</kbd>/`n` stay |
| Session picker | Type to filter titles (fuzzy, from the first keystroke), <kbd>↑</kbd>/<kbd>↓</kbd> (<kbd>Ctrl+P</kbd>/<kbd>Ctrl+N</kbd>) move, <kbd>Enter</kbd> resume, <kbd>Ctrl+D</kbd> delete then <kbd>Ctrl+D</kbd> again to confirm, <kbd>Ctrl+O</kbd> new session, <kbd>Esc</kbd> close |
| Attach finder | Type to filter files (fuzzy), <kbd>↑</kbd>/<kbd>↓</kbd> move, <kbd>Enter</kbd>/<kbd>Tab</kbd> attach, <kbd>Ctrl+U</kbd> clear the query, <kbd>Ctrl+D</kbd> change the directory searched, <kbd>Esc</kbd>/<kbd>Ctrl+C</kbd> close |
| Directory prompt | Edit the search root (`~`, relative or absolute), <kbd>Tab</kbd> complete the highlighted hint, <kbd>↑</kbd>/<kbd>↓</kbd> pick a hint, <kbd>Enter</kbd> search there, <kbd>Esc</kbd> back to the finder |
| Manage attachments | <kbd>↑</kbd>/<kbd>↓</kbd> move, `a` or <kbd>Ctrl+A</kbd> add through the finder, <kbd>Delete</kbd>/<kbd>Ctrl+X</kbd> remove, <kbd>Ctrl+↑</kbd>/<kbd>↓</kbd> (<kbd>Alt+K</kbd>/<kbd>Alt+J</kbd>) change the send order, <kbd>Home</kbd>/<kbd>End</kbd> jump, <kbd>Enter</kbd>/<kbd>Esc</kbd>/`q` close |
| Unstaged changes | `s` stage everything and send, `c` send anyway, <kbd>Esc</kbd> cancel and give the draft back |
| Invalid slash command | <kbd>Enter</kbd> send the held text anyway, <kbd>Esc</kbd> hand it back to the composer |
| Command menu | <kbd>↑</kbd>/<kbd>↓</kbd> navigate, <kbd>Enter</kbd> run, <kbd>Esc</kbd> close |
| Slash-command menu | <kbd>Tab</kbd> complete, <kbd>↑</kbd>/<kbd>↓</kbd> select, <kbd>Enter</kbd> run, <kbd>Esc</kbd> dismiss |
| Image viewer | <kbd>←</kbd>/<kbd>h</kbd> and <kbd>→</kbd>/<kbd>l</kbd> step, <kbd>Esc</kbd>/`q` close |

## Mouse

Drag with the left button to select text in the input or chat. Enable
`copy-on-select` in the [`ui`](/docs/configuration/ui) config to copy
automatically. Clicking an attached image opens the
[viewer](/docs/usage/commands); clicking a subagent block opens its drawer,
and clicking the dimmed area beside an open drawer closes it. Dropping a file
onto the terminal pastes its path into the composer, which picks it up as an
attachment. The footer row shows the keys that apply to whatever is on screen,
and the sidebar and collapsed footer show the workspace's current git branch
(`⎇ …`), refreshed at the start of every turn.
