---
title: Key bindings
description: "Rebind main-screen shortcuts with a `keys { … }` section."
group: Configuration
order: 12
---

Main-screen shortcuts are configurable under a top-level `keys { … }` section
in `shuvarie.kdl` or the global `config.kdl`. Each child is an action name
followed by one or more chord strings; the chords **replace** the action's
defaults. An action named with no chords is unbound, and an action left out
keeps its default.

```kdl
keys {
    command-menu "Ctrl+K"
    history-search "Ctrl+R" "F3"
    cycle-variant          // unbound
    scene-prev "Alt+,"     // scenes: also `scene-next`
    tab-prev "Alt+H"       // tabs: also `tab-next`, `tab-1` … `tab-9`
    attach-clipboard "Ctrl+V"
}
```

Chords use `Ctrl`, `Alt`, `Shift`, and `Super` (also `Cmd`/`Command`/`Win`/
`Meta`) joined with `+`, plus `Enter`/`Return`, `Esc`/`Escape`, `Tab`,
`BackTab`, `Backspace`/`Bs`, `Del`/`Delete`, `Ins`/`Insert`, `Home`, `End`,
`PgUp`/`PageUp`, `PgDn`/`PageDown`, arrows (`Left` or `←`, and so on),
`Space`, single characters, and `F1`–`F35`. Modifier and key names are
case-insensitive; write `Shift` explicitly — an uppercase letter does not
imply it. An unknown action, an unknown modifier or an invalid chord is a
config error showing the expected spellings.

## Actions and defaults

| Action | Default |
| ------ | ------- |
| `quit` | <kbd>Ctrl+C</kbd> |
| `copy` | <kbd>Ctrl+C</kbd> |
| `clear-input` | <kbd>Ctrl+C</kbd> |
| `cut` | <kbd>Ctrl+X</kbd> |
| `command-menu` | <kbd>Ctrl+M</kbd> |
| `history-search` | <kbd>Ctrl+R</kbd> |
| `cycle-variant` | <kbd>Ctrl+T</kbd>, <kbd>Ctrl+Shift+T</kbd> |
| `scene-prev` / `scene-next` | <kbd>Ctrl+Alt+←</kbd> / <kbd>Ctrl+Alt+→</kbd> |
| `tab-prev` / `tab-next` | <kbd>Alt+←</kbd> / <kbd>Alt+→</kbd> |
| `tab-1` … `tab-9` | <kbd>Ctrl+1</kbd> … <kbd>Ctrl+9</kbd> |
| `attach-clipboard` | <kbd>Ctrl+Shift+V</kbd>, <kbd>Alt+Shift+V</kbd> |
| `toggle-drawer` | <kbd>Ctrl+O</kbd> |
| `sidebar-toggle` | <kbd>Ctrl+W</kbd> |
| `recall-steered` | <kbd>Alt+↑</kbd> |
| `recall-steered-stack` | <kbd>Alt+Shift+↑</kbd> |
| `scroll-up` / `scroll-down` | <kbd>Ctrl+P</kbd> / <kbd>Ctrl+N</kbd> |
| `scroll-half-up` | <kbd>Ctrl+U</kbd>, <kbd>Alt+V</kbd> |
| `scroll-half-down` | <kbd>Ctrl+D</kbd>, <kbd>Ctrl+V</kbd> |
| `scroll-page-up` / `scroll-page-down` | <kbd>Ctrl+B</kbd> / <kbd>Ctrl+F</kbd> |

`copy`, `clear-input` and `quit` may share a chord because they act
contextually: copy applies when there is a selection, clear-input when the
draft is non-empty, and quit otherwise. Footer hints reflect the configured
chords, and on macOS builds hint labels use Apple's symbols (`⌃`, `⌥`, `⇧`)
for the same Ctrl/Alt bindings.

## Not remapped

Overlay-local keys (the pickers, popups and drawers), text-editing and
navigation chords (Emacs editing, chat-focus `j`/`k`/`g`/`G`, `Tab` into the
chat) are deliberately not part of this section. See
[Keybindings](/docs/usage/keybindings) for the full fixed set.

## In the config chain

`keys` is an ordinary top-level section, so the highest-priority layer that
defines it wins wholesale — a workspace `keys { … }` replaces the global
`keys { … }` rather than merging action by action. Repeat every action you
want to keep customised in the higher layer, or keep the overrides in one
place; the [`/settings`](/docs/usage/commands) overlay edits the global and
local layers in one view.
