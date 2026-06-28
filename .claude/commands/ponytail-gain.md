---
description: Show ponytail's measured impact scoreboard (less code, cost, time)
---

Show the ponytail gain scoreboard. One shot, change nothing: do not switch mode, write flag files, or persist anything.

Render the published benchmark medians (5 everyday tasks; models Haiku, Sonnet, Opus; source `benchmarks/` and the README) as plain ASCII bars:

```
  ponytail gain                     benchmark median · 5 tasks · 3 models

  Lines of code   no-skill  ████████████████████  100%
                  ponytail  ██▌·················    6–20%   ▼ 80–94%
  Cost            no-skill  ████████████████████  100%
                  ponytail  █████▌··············   23–53%  ▼ 47–77%
  Speed           ponytail  ▸ 3–6× faster

  This repo:  /ponytail-debt  (shortcuts you deferred)
              /ponytail-audit (what's still cuttable)
```

The bar length shows the measured range; the label carries the exact figure. These are benchmark medians, not this repo.

**Honesty boundary:** NEVER print a per-repo savings number ("you saved X lines/tokens here"). The unbuilt version was never written, so there is no real baseline to subtract from in a live repo. The only real per-repo figures come from `/ponytail-debt` (a counted ledger) and `/ponytail-audit` (what is still cuttable). Point there instead of inventing a number.

**Boundaries:** One-shot display. Edits nothing, changes no mode.
