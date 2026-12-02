# <Project> vN: plan pack

> Status: <one line>. Next: <quest or release>.

## The idea
<What it is, who it is for, the problem it solves.>

## Decisions (agreed)
<!-- One line each, dated, and who decided: "PO decided" or "agent default, change any time". -->
- YYYY-MM-DD · <area> · <decision> (<who>)

## Part A: Project brief (give to every new AI session first)
```text
I'm building <project>, <one line>. <Who uses it.>
How I work: <step size, shell, level of detail>.
Repository: <path or URL>. Branch rules: main = released; one branch per release vX.Y/codename; commit after every quest as "Quest N: what works now"; merge when used (or waiver recorded), then tag.
Data that must never be lost: <...>. Back up before any migration; try it on a copy first.
Stack (decided, don't re-debate): <...>.
Existing guardrails: <...>.
Current state: <version, what works>.
```

## Part B: Release brief (vX.Y "codename")
<Goal in one line. Scope in / out. Constraints.>

## Part C: Quests (30-60 min each, each ends with something visible)
| # | Quest | Done when |
|---|-------|-----------|
| 0 | Branch, backup, housekeeping | Branch exists, backup verified, docs match |
| 1 | Test baseline | Tests pass on current code |
| ... | ... | ... |
| MILESTONE | Use it for a few days, park annoyances | PO confirms "used it" or records a waiver |
| N | Release vX.Y.0: README, CHANGELOG, merge, tag | Tagged and live |

## Part D: Roadmap
- vX.Y+1 "<codename>": <one line>

## Part E: Open decisions (park, don't block)
- <decision>: default <...>

## Part F: Prompts
- **Start a quest:** "Quest N: name. Only this step. Stop at done-when. Choose defaults and tell me in one line. Remind me to commit."
- **It broke:** "Exact error: ... Smallest fix only. Don't refactor anything else."
- **Park an idea:** "Add this to the parking lot under the right release, then return me to Quest N."
- **Wrap a session:** "Summarise in 5 lines: what works, next quest, what to remember. Then the commit message."

## Part G: Rules
- One quest per sitting. Stop at "done when".
- Commit after every quest. Merge only when used (or a waiver is recorded).
- Back up before any migration.
- New ideas go to PARKING_LOT.md.
- <project-specific rules>
