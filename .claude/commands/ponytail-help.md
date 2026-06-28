---
description: Quick reference for ponytail levels, skills, and commands
---

Display this reference card. One-shot, do NOT change mode, write flag files, or persist anything.

## Levels

| Level | Trigger | What changes |
|-------|---------|-------------|
| **Lite** | `/ponytail lite` | Build what's asked, name the lazier alternative in one line. |
| **Full** | `/ponytail` | The ladder enforced: YAGNI → stdlib → native → one line → minimum. Default. |
| **Ultra** | `/ponytail ultra` | YAGNI extremist. Deletion before addition. Challenges requirements before building. |

Level sticks until changed or session end.

## Commands

| Command | What it does |
|---------|-------------|
| `/ponytail [lite\|full\|ultra\|off]` | Activate lazy mode at the chosen intensity. |
| `/ponytail-review` | Over-engineering review of the current diff: `L42: yagni: factory, one product. Inline.` |
| `/ponytail-audit` | Same as review but scans the entire repo, ranked biggest cut first. |
| `/ponytail-debt` | Harvest `ponytail:` comments into a tracked debt ledger. |
| `/ponytail-gain` | Measured-impact scoreboard: less code, less cost, more speed. |
| `/ponytail-help` | This card. |

## Deactivate

Say "stop ponytail" or "normal mode". Resume anytime with `/ponytail`. `/ponytail off` also works.

## The Ladder

Before any code, walk these rungs (stop at the first that applies):

1. Does this need to exist? (YAGNI)
2. Already in this codebase?
3. Stdlib covers it?
4. Native platform feature?
5. Already-installed dependency?
6. Can it be one line?
7. Minimum working code only

## Boundaries

Never simplify: security, input validation, error handling, accessibility, or anything explicitly requested.

## More

Full docs + examples: https://github.com/DietrichGebert/ponytail
