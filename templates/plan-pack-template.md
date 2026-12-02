# <Project> vN: plan pack

> Status: <one line>. Next: <quest or release>.

## The idea
<What it is, who it is for, the problem it solves.>

## Decisions
Logged in [decisions.md](decisions.md). That file is the only decision log.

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
| 0 | Branch, backup (if there is data), housekeeping | Branch exists, backup verified if there is data, docs match |
| 1 | Test baseline | Tests pass on current code |
| ... | ... | ... |
| MILESTONE | Use it for a few days, park annoyances | PO confirms "used it" or records a waiver |
| N | Release vX.Y.0: README, CHANGELOG, merge, tag | Tagged and live |

## Part D: Roadmap
- vX.Y+1 "<codename>": <one line>

## Part E: Open decisions (park, don't block)
- <decision>: default <...>

## Part F: Prompts
See [prompts.md](prompts.md): Start a quest, It broke, Park an idea, Wrap a session, Plan a release, Health check.

## Part G: Rules
- One quest per sitting. Stop at "done when".
- Commit after every quest. Merge only when used (or a waiver is recorded).
- Back up before any migration.
- New ideas go to PARKING_LOT.md.
- <project-specific rules>
