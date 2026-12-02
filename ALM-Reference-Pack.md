# AI-Assisted ALM Reference Pack

Version 1.1.0 (unreleased)

## Purpose and how to use this pack

This pack is a repeatable application lifecycle (ALM) for building software with AI coding agents. It is tool- and stack-agnostic: it assumes Git, a hosted repository (GitHub or Azure Repos) and any agentic coding assistant, such as GitHub Copilot or Claude Code.

**Who it is for:** a product owner who directs AI agents, often a solo builder or a small team with little time for manual code review.

**What it gives you:**

- A cycle from idea to release, broken into small, testable steps called quests.
- Roles for the human owner and for each AI agent.
- Version-control conventions that keep agent work safe and reversible.
- A small set of governance files that give every new AI session the same memory.
- Optional modules (security review, dashboard, CI, team practices) to add when they earn their place.

**How to use it:** read the principles and the cycle once. Then use the second doc, the [ALM Setup Kit](ALM-Setup-Kit.md), to start a new project or adapt an existing one: it explains how to give the pack to your AI and holds paste-ready prompts and example agent files. The AI starts from [START-HERE](START-HERE.md). Treat everything else here as a menu: adopt a part when you feel its absence.

**Fit with existing guardrails:** where your organisation already has security, compliance or release controls, those win. This pack slots around them; it never replaces them.

## Core principles

Ten rules; each one prevents a specific failure that shows up when AI writes most of the code.

1. **Small steps that end in something visible.** A quest takes 30 to 60 minutes and has a "done when" you can see or test. Stop there; no bonus features.
2. **The plan lives in the repo, not in chat.** AI sessions forget. A written plan pack, given to every new session, is the project's memory.
3. **Defaults beat decisions.** The agent picks a sensible default and states it in one line. The owner only stops for decisions that change direction.
4. **Park ideas, don't build them.** New ideas go to a parking lot file. Nothing is acted on until the current version is in real use.
5. **Every change is reversible.** Branch per release, commit per quest, tag per release, back up before any data change.
6. **Protect real data above all.** Migrations are additive, tried on a copy first and backed up first. Test-only features touch a sandbox, never live data.
7. **Tests before ports and rewrites.** Lock current behaviour in tests, then move it. Parity checks prove nothing changed.
8. **Use it before you release it, or waive it knowingly.** A milestone is real use, not "it compiles". The owner may skip testing to keep momentum, accepting the result may not be what they expected.
9. **Repeat chores belong to specialist agents or scripts.** Logging, reviews and checks get fixed instructions and run automatically, not from memory.
10. **Utility first, polish later.** Re-check the roadmap against real value whenever direction changes; gate risky features behind settled foundations.

## Roles

The owner decides and uses; the lead agent builds; specialist agents handle checks and records so nothing depends on anyone remembering.

| Role | Who | Owns | Never does | Required? |
| --- | --- | --- | --- | --- |
| Product owner (PO) | Human | Vision, priorities, direction changes, milestone sign-off or waiver, approvals for risky actions | Writes the plan alone; the agent drafts, the owner agrees | Yes |
| Lead agent | Main AI coding session (any assistant) | Plans quests, writes code and tests, commits, drafts release notes, proposes defaults | Merges, tags, pushes or deletes without approval | Yes |
| Project logger | Specialist agent, or a script | Keeps the decision log and project record (and dashboard, if used) current after each quest, release or decision | Edits code, commits or switches branch | Recommended |
| Security reviewer | Specialist agent with read-only access | Plain-English risk review before releases, new dependencies, keys, or going online | Changes code unless asked | Optional; skip where org guardrails already cover it |
| Code reviewer | Specialist agent, a second model, or a person | Reviews a branch or PR against the quest's "done when" | Approves its own lead agent's work as final | Optional |
| Researcher | Subagent or separate chat | Wide searches, option research, spikes | Makes decisions | Optional |

Use a cheaper or faster model for clerical roles (logging) and read-only access for auditing roles (security, review).

## The cycle at a glance

Most time is spent in the quest loop; two gates stop a release: real use (or a recorded waiver), then whatever release checks your project has chosen.

```mermaid
flowchart LR
    V[Vision<br/>brief, constraints] --> P[Release plan<br/>8 to 16 quests]
    P --> S[Setup<br/>branch + test base]
    S --> B[Build quest<br/>code, tests, commit]
    B --> VE[Verify<br/>done-when shown]
    VE -- next quest --> B
    VE -- all quests done --> M{{Milestone<br/>gate: used or waived}}
    M --> RP{{Release prep<br/>gate: checks pass}}
    RP --> R[Release<br/>merge, tag, deploy]
    R --> O[Operate<br/>real use, patches]
    O --> SR[Strategy review<br/>park or re-plan]
    SR -- next release --> P
```

A release starts from the plan and repeats build and verify one quest at a time. It ships once the owner has used it or waived that, and the release checks pass: tests and CI if used, the security review if used, your organisation's own controls. Each strategy review feeds the next release plan.

## Phase by phase

Each phase has one output you can point to; if the output doesn't exist, the phase isn't done.

| # | Phase | What happens | AI does | Owner does | Output (exit gate) |
| --- | --- | --- | --- | --- | --- |
| 1 | Vision | State the idea, the user, the problem and the constraints | Asks questions, drafts the brief, lists open decisions | Answers, picks direction | Project brief (Part A of the plan pack) |
| 2 | Release plan | Choose the next version's scope and codename; break it into 8 to 16 quests | Drafts quests with "done when" lines, flags risks and spikes | Agrees scope, cuts extras to the parking lot | Release brief + quest table in the plan pack |
| 3 | Setup | Branch, backup, test baseline, housekeeping (Quests 0 and 1) | Creates branch, test harness, first tests | Creates accounts, access and secrets | Branch exists, tests pass on current code |
| 4 | Build quest | One quest per sitting | Writes code + tests, runs them, reports in 5 lines | Watches the visible result | Commit "Quest N: what works now" + log entry |
| 5 | Verify | Tests, parity checks, preview in a browser or on a device | Runs tests, captures proof (screenshot, output) | Tries it for real | "Done when" met and shown |
| 6 | Milestone | Use the build for a few days | Turns feedback into change requests | Uses it and parks annoyances, or waives testing knowingly | Owner confirms "used it" or records a waiver |
| 7 | Release prep | README, CHANGELOG, version bump, chosen release checks | Drafts notes, runs checks (CI, security review if used) | Reviews findings, approves | Checks pass or exceptions are approved |
| 8 | Release | Merge to main, tag, push, deploy, migrate real data | Runs the steps, verifies the deploy | Approves merge, tag and push | Tag vX.Y.Z on main, live and working |
| 9 | Operate | Real use, backups, small fixes as patch releases | Diagnoses with "smallest fix only" | Reports what broke | Patch tags (vX.Y.1) as needed |
| 10 | Review | Strategy review: what was useful, what to park, what next | Drafts options with a recommendation | Decides; logs any pivot | Updated roadmap, parking lot and decision log |

**Course changes are normal.** Direction can change mid-release, and a review can re-order the roadmap. Handle it the same way every time: re-plan the remaining quests in the plan pack, log the pivot, and move dropped work to the parking lot. Never drop scope silently.

## Version control conventions

Git is the safety net that lets you say yes to an agent quickly: every step is a commit you can undo. The conventions below work on GitHub, Azure Repos or any Git host.

| Thing | Convention | Why it helps |
| --- | --- | --- |
| Main branch (`main` here; use your repository's own name) | Always the working, released version | There is always a known-good version to return to |
| Release branch | One per version, named `vX.Y/codename` | A release can be abandoned or paused without touching main |
| Task branches | One per agent task, merged into the release branch | Parallel or experimental work can't break the release branch |
| Commits | One per quest; the message says what works now, e.g. "Quest 4: user can reset their password" | History reads as a list of working features; any quest can be undone |
| Other commits | Prefixed by area: "Plan: …", "Changelog: …", "Parking lot: …" | Planning changes are easy to find and review |
| Tags | Semantic version on main after merge (`v1.2.0`, patch `v1.2.1`) | Every release can be checked out and rebuilt |
| Merge rule | Merge when it works AND the owner has used it, or the owner waives testing, accepting it may not be what they expected, so development can continue. Record the waiver in the decision log | Keeps quality honest without blocking momentum |
| Remote | Use whatever hosting your organisation allows; push only with owner approval | Agents never publish work by themselves |
| Pull requests | Optional when working solo; use them when you want a review step or your platform requires it. End the body with what was tested | A natural place for a reviewer agent or a person to check work |
| Ignored files | Secrets, local data, environments, caches | Nothing sensitive reaches the repository |

**Rules for agents:**

- Never force-push, rewrite history, or delete branches without approval.
- Never commit secrets.
- Commit before handing work to another session or agent.

### Isolated workspaces (recommended approach to worktrees)

The principle is tool-neutral: **each agent task gets its own workspace and branch, and a few shared files have exactly one owner.** How you get the isolated workspace depends on where you develop.

| Situation | How to isolate | Works with |
| --- | --- | --- |
| Solo, one agent at a time (the default) | One branch per release in a single checkout; no worktrees needed | Any tool |
| Two or more local agents in parallel | Git worktrees: `git worktree add ../<repo>-<task> -b task/<name>` gives a second folder on its own branch, sharing one repo | Any tool, any IDE; some assistants create them automatically |
| Cloud development environments | One environment per task branch (e.g. a GitHub Codespace or a Microsoft Dev Box), which is isolated by design | Any tool that runs there |
| Cloud coding agents | Assign an issue or task; the agent works in its own cloud environment and branch, then opens a draft PR (e.g. GitHub Copilot cloud agent) | The hosting platform's agent |

**Shared single copies.** Some files must have one live version, e.g. the dashboard or decision log. Keep them on main and let only one role (usually the logger) edit them, always in the main checkout. Other workspaces read them but never edit them.

**Recommendation:** start with the solo default. Add worktrees, or extra cloud environments, only when you actually run agents in parallel.

## Agentic workflow setup

Four layers make any AI assistant behave the same way every session: instruction files, specialist agents, memory, and guardrails.

**1. Instruction files.** Rules the assistant reads automatically at the start of every session.

- Put tool-neutral rules in one shared file (`AGENTS.md` is a widely supported convention). Point any tool-specific file at it, so rules live in one place.
- Write each rule as one line with a trigger: "after a quest is committed, update the log". Rules without triggers get forgotten.
- Include the hard limits: what needs approval, what must never be touched.

**2. Specialist agents.** One definition file per role from the Roles table.

- Each file gives: a name, a description of *when* to use it, the tools or access it may use, and one output.
- Add a list of things it must never do.
- Keep a plain-text version of each agent's steps, so a tool without custom agents can still follow them.

**3. Memory.**

- Project memory: the plan pack, parking lot, changelog and decision log, all in the repository.
- Session memory: a five-line "wrap a session" summary, pasted into the next session.
- Personal memory, if the tool has it: owner preferences and current state, kept short.

**4. Guardrails.**

- Approval required for: merge, tag, push, delete, force operations, new dependencies, new keys or secrets, and anything going online.
- Agents never hold production credentials; people create accounts and secrets.
- One documented way to run and preview the app, so every session tests it the same way.
- Existing organisational controls (branch policies, required reviews, scanning) take priority over anything here.

**Where each layer lives in common tools** (names change often; check your tool's current docs):

| Layer | GitHub Copilot (VS Code / Visual Studio / github.com) | Claude Code | Any other assistant |
| --- | --- | --- | --- |
| Shared rules | `AGENTS.md` (read by VS Code chat, the cloud agent and CLI). Visual Studio chat and github.com chat don't read it, so also use the file below | `AGENTS.md`, read directly by recent versions if there is no `CLAUDE.md`; otherwise add `@AGENTS.md` to `CLAUDE.md` | `AGENTS.md`, or paste the project brief |
| Tool-specific rules | `.github/copilot-instructions.md`; path rules in `.github/instructions/**/*.instructions.md` | `CLAUDE.md` | The tool's rules or system-prompt file |
| Specialist agents | Custom agents in `.github/agents/<name>.agent.md` | Subagents in `.claude/agents/<name>.md` | A saved prompt per role in `docs/agents/` |
| Reusable prompts | Skills; prompt files (`.github/prompts/*.prompt.md`) are being phased out in VS Code | Slash commands or skills | `docs/prompts.md` |
| Isolated work | Copilot cloud agent (own branch, draft PR), Codespaces | Git worktrees | Git worktrees or separate clones |
| Automated checks | GitHub Actions or Azure Pipelines | Hooks + CI | CI |

**Standard prompts** (short forms; full versions are in the ALM Setup Kit and the project's `docs/prompts.md`):

| Prompt | Use |
| --- | --- |
| Start a quest | "Quest N: name. Only this step. Stop at done-when. Choose defaults and tell me in one line. Remind me to commit." |
| It broke | "Exact error: … Smallest fix only. Don't refactor anything else." |
| Park an idea | "Add this to the parking lot under the right release, then return me to Quest N." |
| Wrap a session | "Summarise in 5 lines: what works, next quest, what to remember. Then the commit message." |

## Governance

Four core files give the owner control without meetings; each has one owner and one trigger for updating it.

| Artefact | What it holds | Updated by | When |
| --- | --- | --- | --- |
| Plan pack (`docs/<project>-vN-pack.md`) | Brief, decisions, quests, roadmap, prompts, rules | Lead agent, owner agrees | Start of a release; any re-plan |
| `PARKING_LOT.md` | Ideas and change requests, filed under a future release | Lead agent | Whenever a new idea appears |
| `CHANGELOG.md` | User-visible changes: `Unreleased`, then per version | Lead agent | Each user-visible quest; renamed at release |
| `README.md` | What it is, how to run it, a table of key files | Lead agent | Release prep |

**Decision records.** Log each decision as date, area and one line, and say who made it: "PO decided" or "agent default, change any time". Defaults can then be revisited without second-guessing. Testing waivers are recorded here too.

**Pivots.** When the roadmap changes, log what each affected release became: parked, dropped, folded into another, or moved.

**Data safety.** Back up before any migration, try migrations on a copy, keep test-only features in a sandbox, and give users a one-step "back up now".

## Optional modules

Add these when they earn their place; skip any that your organisation's existing guardrails already cover.

| Module | What it adds | When to add it | Default |
| --- | --- | --- | --- |
| Security review | A read-only reviewer agent writes `docs/security-review.md`: a dated verdict, a risk table and a "before going online" list | No existing security process covers the project, or before anything goes online | Off where org controls exist; recommended otherwise |
| Dashboard | One live page showing roadmap, active quests, log, decisions and parking lot, kept current by the logger | The PO wants status at a glance, or reports to others | Off. If chosen, the Setup Kit's dashboard prompt builds one around the information the PO asks for |
| CI (continuous integration) | Tests run automatically on every push or PR | As soon as there are tests | Recommended (see below) |
| Team practices | Required PR reviews, branch protection, CODEOWNERS | More than one person merges | Off: this pack is solo-first |

**CI in cloud-based development.** CI suits cloud development well, because it never runs on your machine. When code is pushed, the hosting platform runs the tests on its own servers (GitHub Actions or Azure Pipelines) and shows a pass or fail on the commit or PR. Where you write the code (a laptop, a Codespace, a Dev Box, or a cloud agent) doesn't matter. Start with one job that runs the test suite; agents can read the result and fix failures.

**If you use a security review**, the usual triggers are: before tagging a version, adding a dependency, adding a key or secret, or putting anything online. Treat High findings as a prompt for an owner decision, not an automatic block, unless your organisation says otherwise. Watch for agent-specific risks: invented package names, secrets in history, and debug features reachable in production.

## Starter kit

The minimum set of files for a new repository; START-HERE has the AI create them with you, and the ALM Setup Kit has example agent files. Ready-to-copy versions are in [`templates/`](templates/).

**Repo layout** (core files first; bracketed items are optional or tool-specific)

```text
AGENTS.md                 shared rules for any AI assistant
README.md
CHANGELOG.md
PARKING_LOT.md
.gitignore                secrets, local data, environments
docs/<project>-v1-pack.md the plan pack
docs/prompts.md           standard prompts
docs/decisions.md         decision log
docs/agents/              plain-text agent definitions (logger, reviewers)
tests/
tools/                    backup, dry-run migration, checks
[tool-specific rules]     e.g. .github/copilot-instructions.md, CLAUDE.md
[tool-specific agents]    e.g. .github/agents/, .claude/agents/
[CI workflow]             e.g. .github/workflows/test.yml, azure-pipelines.yml
[docs/dashboard.html]     optional dashboard
[docs/security-review.md] optional security review
```

**Plan pack template:** see [`templates/plan-pack-template.md`](templates/plan-pack-template.md).

**The project brief must cover:** who the product is for; how the owner likes to work (step size, shell, level of detail); repository location and branch rules; data that must never be lost; the stack, marked "decided, don't re-debate"; existing organisational guardrails; the current state.

**Quest checklist**

- [ ] On the release branch or a task branch off it
- [ ] "Done when" written before starting
- [ ] Tests added or updated, all passing
- [ ] Visible result shown (screenshot, preview, output)
- [ ] CHANGELOG updated if user-visible
- [ ] Committed as "Quest N: what works now"
- [ ] Log updated (by the logger or by hand)

**Release checklist**

- [ ] Milestone confirmed by real use, or a waiver recorded
- [ ] Chosen release checks pass (CI, security review, org controls)
- [ ] README, CHANGELOG and version number updated
- [ ] Backup taken; migration tried on a copy
- [ ] Merged to main and tagged (with approval)
- [ ] Pushed / deployed and checked live
- [ ] Log and roadmap updated

## Pitfalls and lessons

Most problems come from scope and memory, not from code.

| Pitfall | What it looks like | Counter-measure |
| --- | --- | --- |
| Scope creep | "While we're here…" features inside a quest | Stop at "done when"; park the rest |
| Lost context | A new session re-debates the stack or forgets decisions | Give the project brief first; mark the stack "decided" |
| Untested releases | Shipping a version nobody has used, by accident | Merge only after real use or a recorded waiver |
| Silent pivots | Plans change in chat but not on paper | Log pivots; update the plan pack and parking lot |
| Big-bang rewrites | Porting everything at once, then debugging blind | Port in quests with parity tests; move real use over early |
| Data loss | A migration or test feature touches real data | Backup, try on a copy, sandbox for test tools |
| Agent overreach | An agent refactors unrelated code or pushes | "Smallest fix only"; approvals for push, merge, delete |
| Edit collisions | Two sessions edit the same file | Isolated workspaces; one owner for shared files |
| Process vs guardrails | Pack rules clash with company controls | Company controls win; turn the matching module off |
| Stuck loops | Rewriting the same thing for an hour | 15-minute rule: use the "It broke" prompt |

**Decisions in this version**

| Question | Decision |
| --- | --- |
| Team variant or solo-first? | Solo-first; team practices are an optional module |
| CI by default? | Optional, but recommended |
| Example agent files? | Included, in generic form, in the ALM Setup Kit and `templates/` |
| Term for a work step | "Quest", for now |
| Security review and dashboard | Optional modules; existing org guardrails take priority |
