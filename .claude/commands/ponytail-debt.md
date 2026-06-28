---
description: Harvest ponytail: comments into a tracked debt ledger
---

Harvest every `ponytail:` comment in this repository into a debt ledger so deferrals do not rot into "later means never".

Grep the whole tree for comment markers, skipping `node_modules`, `.git`, and build output:

```
grep -rnE '(#|//) ?ponytail:' .
```

(Add other comment prefixes if the stack uses them — `<!--`, `--`, `%`, etc.)

Each hit is one ledger row. One row per marker, grouped by file:

`<file>:<line> — <what was simplified>. ceiling: <the limit named in the comment>. upgrade: <the trigger to revisit>.`

The convention is `ponytail: <ceiling>, <upgrade path>` — pull the ceiling and the trigger straight from the comment.

Flag the rot risk: any `ponytail:` comment that names no upgrade path or trigger gets a `no-trigger` tag. Those are the ones that silently rot.

End with: `<N> markers, <M> with no trigger.`
If none: `No ponytail: debt. Clean ledger.`

**Boundaries:** Reads and reports only, changes nothing. To persist the ledger, ask and it writes to a file (e.g. `PONYTAIL-DEBT.md`). One-shot.
