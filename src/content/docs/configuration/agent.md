---
title: Agent & context
description: "System prelude, context files and history compaction."
group: Configuration
order: 3
---

## agent & retry

```kdl
agent {
    max-turns 0          // 0 = unlimited
    worker-max-turns 0   // 0 = unlimited; caps a subagent worker's own turns
}
retry {
    max-retries 10       // auto-retry on timeout/reset/HTTP 408/429/5xx; 0 disables
}
```

Retries back off on a ladder: 3 s, 5 s, 10 s, 20 s, 30 s, 60 s, …

A retry **resumes the turn** instead of replaying it. The failed attempt's
partial reply and the tool calls that already returned ride the retried
request, so the model carries on with the work it had done and re-issues only
what it still needs — the prompt is not sent again as a fresh request, and
the reply lands on the same turn rather than under a second, half-finished
one. See [Sessions](/docs/usage/sessions).

## context

Context-window management (enabled by default; `disabled #true` turns it
off). One shared input-token budget drives trimming, the overflow guard and
compaction:

```kdl
context {
    reserved 0                      // tokens kept for the model's reply; 0 derives it from the window
    keep-recent-tokens 0            // tokens kept verbatim as the "tail"; 0 derives a share of the window
    tool-output-max-chars 16000     // cap on tool output sent to the model (truncated with a read hint); 0 disables
    tool-output-max-bytes 50000     // byte cap applied on top of the char cap; 0 disables
    prune-tool-results #true        // replace stale tool results in the request with a one-line skeleton
    transcript-dir "/mnt/big"       // where compaction spills replaced regions (default: platform data dir)
    fallback-context-length 128000  // used when the model catalog has no context length
}
```

The reserve and the recent tail follow the active model's window rather than a
fixed number: the input budget is `context_length − reserved`, and compaction
triggers once the measured input leaves less than the reserve free. Setting
`reserved` replaces the derived reserve; setting `keep-recent-tokens` holds
the tail to that budget (still bounded by the window's cap). Only a catalog
window is treated as a fact — `fallback-context-length` bounds the request
for trimming, but it never drives the measured compaction stop for a custom
model.

When the input budget is exceeded, Shuvarie **compacts**: older messages are
summarized by the model (the recent tail stays verbatim) and the summary is
spliced in at the cut point, so the ride goes on unbroken. The replaced
regions are spilled to `transcript-dir` (default `$XDG_DATA_HOME/shuvarie`,
under its `compaction/<session>/` subdirectory) before the checkpoint points
at them, so the full history is never lost:

- `/compact [instruction]` runs compaction on demand; the optional instruction
  focuses the summary.
- [`/uncompact`](/docs/usage/commands) undoes the newest compaction — the
  transcript was never rewritten, so it is a pointer write and the full
  history comes back.

With `prune-tool-results #true` (the default), the output of tool calls that
are no longer in the recent working set is replaced **in the request only** by
a one-line skeleton naming what ran. The call itself stays, so the model
knows what it already tried and can run it again; stored history, the chat
pane and a later compaction all keep the full text.
