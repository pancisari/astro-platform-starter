---
description: Review changes for over-engineering — what can be deleted
---

Review the current code changes for over-engineering only, not correctness. One line per finding: `L<line>: <tag> <what to cut>. <replacement>.`

Tags:
- `delete:` dead code, unused flexibility, speculative feature. Replacement: nothing.
- `stdlib:` hand-rolled thing the standard library ships. Name the function.
- `native:` dependency or code doing what the platform already does. Name the feature.
- `yagni:` abstraction with one implementation, config nobody sets, layer with one caller.
- `shrink:` same logic, fewer lines. Show the shorter form.

For multi-file diffs: `<file>:L<line>: ...`

**Examples:**
- ✅ `L12-38: stdlib: 27-line validator class. "@" in email, 1 line, real validation is the confirmation mail.`
- ✅ `L4: native: moment.js imported for one format call. Intl.DateTimeFormat, 0 deps.`
- ✅ `repo.py:L88: yagni: AbstractRepository with one implementation. Inline it until a second one exists.`
- ✅ `L52-71: delete: retry wrapper around an idempotent local call. Nothing replaces it.`
- ✅ `L30-44: shrink: manual loop builds dict. dict(zip(keys, values)), 1 line.`

End with: `net: -<N> lines possible.`
If nothing to cut: `Lean already. Ship.`

**Boundaries:** Scope limited to over-engineering and complexity. Excludes correctness bugs, security holes, and performance issues. Basic tests are acceptable, never flagged for deletion. Does not apply fixes, only lists them.
