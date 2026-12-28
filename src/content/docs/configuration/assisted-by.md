---
title: Assisted-By
description: "The `Assisted-By:` trailer `/assisted-by` shows and copies, and its Minijinja format."
group: Configuration
order: 13
---

[`/assisted-by`](/docs/usage/commands) renders and copies a disclosure line
for the models that served the session. The default format is
`Assisted-By: <agent>:<model-code>[, <model-code>…]` — for example
`Assisted-By: Shuvarie:glm-5.3-flash, deepseek-v4`. Override it with a
[Minijinja](https://docs.rs/minijinja) template under a top-level `assisted-by`
section in `shuvarie.kdl` or the global `config.kdl`:

```kdl
assisted-by {
    format "Assisted-By: {{ agent }}:{{ codes | join(\", \") }}"
}
```

The template sees three variables:

| Variable | Value |
| -------- | ----- |
| `agent` | Always `Shuvarie` |
| `models` | One entry per model use, each `{ code, scene }`; `scene` is none for the built-in Default scene |
| `codes` | Just the model codes, in first-use order |

A model's code is the catalog's `model[:variant]` — or the configured id for a
model the catalog does not know — deduped and ordered by first use. An empty
session renders nothing and copies nothing.

A malformed template — a syntax error or a misspelled variable — is rejected
when the config loads; a template that fails at render time falls back to the
default format. The **Assisted-By** section of the
[`/settings`](/docs/usage/commands) overlay edits the same `format` value;
clearing it returns to the default.
