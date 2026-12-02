# ALM Setup Kit

Version 1.0 · 2026-12-02

Paste-ready prompts and example files for setting up a project in the style of the [AI-Assisted ALM Reference Pack](ALM-Reference-Pack.md), with any AI coding assistant. The example files are also in [`templates/`](templates/), ready to copy.

## How to use the kit

Pick one prompt by situation, fill in the angle-bracket fields, and paste it into your AI assistant's chat or agent mode with the repository open.

| Situation | Use | Takes about |
| --- | --- | --- |
| Brand-new repository | Prompt 1: start a new project | 1 session |
| Existing project, moving to this style | Prompt 2: adopt in an existing project | 1 to 3 sessions |
| Starting the next version | Prompt 3: plan a release | 1 session |
| Something feels off, or every few releases | Prompt 4: health check | 15 minutes |
| The PO wants status at a glance | Prompt 5: tailored dashboard (optional) | 1 session |

**Before any prompt:**

- Know which optional modules you want: security review, dashboard, CI, team practices. If unsure, pick CI only.
- List any organisational guardrails the assistant must respect (branch policies, approved tools, data rules).
- Have the repository open in the assistant's workspace, and work in agent mode, so it can create files.

All prompts tell the assistant to propose before it writes, to work one step at a time, and never to push, merge or delete without approval.

## Prompt 1: Start a new project

Use in an empty or near-empty repository; it ends with the core files in place and Quest 0 ready to start.

```text
You are the lead agent for a new project. Set it up using an AI-assisted ALM process: small quests, a plan pack in the repo, a parking lot, a changelog, a decision log, and Git as the safety net.

PROJECT
- Name: <project name>
- What it is and who it is for: <one or two sentences>
- Stack (decided, don't re-debate): <languages, frameworks, hosting>
- Data that must never be lost: <e.g. user database, uploads, none yet>
- Existing guardrails I must respect: <branch policies, approved tools, data rules, or "none">
- Optional modules I want: <any of: security review, dashboard, CI, team practices>
- How I like to work: <e.g. one small step at a time, PowerShell commands, plain English>

DO THIS, ONE STEP AT A TIME, SHOWING ME EACH FILE BEFORE YOU CREATE IT:
1. Ask me up to 5 questions about anything unclear above. Choose sensible defaults for the rest and tell me each in one line.
2. Create AGENTS.md with the shared rules: work in quests with a "done when"; commit after each quest as "Quest N: what works now"; new ideas go to PARKING_LOT.md; update CHANGELOG.md for user-visible changes; record decisions in the decision log; never push, merge, tag, delete or add dependencies or secrets without my approval.
3. If my assistant has its own rules file, create it and point it at AGENTS.md.
4. Create docs/<project>-v1-pack.md from this outline: The idea, Decisions, Part A project brief, Part B release brief, Part C quests (# | Quest | Done when), Part D roadmap, Part E open decisions, Part F prompts, Part G rules. Fill in Part A from my answers; draft 8 to 16 quests for v1, with Quest 0 = setup and Quest 1 = test baseline.
5. Create README.md, CHANGELOG.md (with an Unreleased section), PARKING_LOT.md, a decision log, and a .gitignore that excludes secrets, local data and environments.
6. Add one agent definition per role I need (logger always; others only for the modules I chose), in my assistant's format and as plain text in docs/agents/.
7. For each optional module I chose, add its files (e.g. a CI workflow that runs the tests).
8. Create the branch v1.0/<codename> and stop. Summarise in 5 lines what exists now and what Quest 0 is. Give me the commit message; don't commit until I say so.
```

## Prompt 2: Adopt in an existing project

Use on a project that already has code and its own ways of working; it reviews first and changes nothing until you approve each step.

```text
I want to move this existing project to an AI-assisted ALM process: small quests with a "done when", a plan pack in the repo, a parking lot, a changelog, a decision log, clear agent rules, and Git as the safety net. Keep what already works.

CONTEXT
- Existing guardrails that win over anything you suggest: <branch policies, required reviews, CI, security tools, approved AI tools>
- Optional modules I want: <security review, dashboard, CI, team practices, or "recommend">
- What hurts today: <e.g. agents forget decisions, big risky changes, no release history>

STEP 1, REVIEW ONLY (change nothing):
Read the repository: README, docs, any AI rules files, branches and tags, the last 30 commits, tests and CI. Then give me a gap table: Practice | What exists now | Gap | Proposed change | Effort (S/M/L). Practices: instruction files, plan/roadmap, quests and done-when, parking lot, changelog, decision log, branch and tag conventions, tests, CI, backups/data safety, agent roles, guardrails.

STEP 2, PLAN:
Turn the gaps into an adoption plan of at most 6 quests, smallest and most useful first. Where an existing file already does the job (e.g. an existing roadmap), adapt it rather than add a new one.

STEP 3, ONE QUEST AT A TIME:
Wait for me to say which quest to do. For each: show the files you will add or change, make the change after I approve, and stop at its "done when". Never rename or move existing files, change CI or branch policies, or delete anything without asking first.
```

## Prompt 3: Plan a release

Use at the start of each version; it produces the release brief and quest table in the plan pack.

```text
Read the plan pack (docs/<project>-v<N>-pack.md), PARKING_LOT.md, CHANGELOG.md and the decision log.

The next release is v<X.Y> "<codename>". Goal in one line: <what the user can do after it>.

1. Propose the scope: what's in, and what stays in the parking lot. Recommend; don't list every option.
2. Draft 8 to 16 quests as a table: # | Quest | Done when. Each quest is 30 to 60 minutes and ends with something I can see or test. Quest 0 = branch + backup + housekeeping; the last quest = release (README, CHANGELOG, merge, tag).
3. Mark a MILESTONE row where I should use the build for a few days before continuing.
4. Flag risky quests (data migrations, new dependencies, anything going online) and say what check each needs.
5. List open decisions with your default for each, one line each.
When I agree, write it into the plan pack as a new release section, create the branch v<X.Y>/<codename>, and log the decision.
```

## Prompt 4: Health check

Use every few releases or when the process feels like it's slipping; it only reports.

```text
Do a process health check of this repository. Change nothing.

Check and report each as OK / Drifting / Missing, with one line of evidence:
- The plan pack matches what's actually built (quests marked done have commits).
- Every quest commit follows "Quest N: what works now".
- CHANGELOG has an Unreleased section and matches user-visible commits since the last tag.
- PARKING_LOT has no ideas that were quietly built.
- The decision log has entries for recent direction changes and any testing waivers.
- Tags exist for every release; main matches the latest tag plus merges.
- Tests exist and pass; CI (if used) is green on the release branch.
- Agent rules (AGENTS.md and any tool-specific files) still match how we work.
- No secrets, local data or environments are committed.
- Optional modules in use are being kept current (security review date, dashboard).

Finish with the 3 fixes that matter most, smallest first, each as a one-line quest with a "done when".
```

## Prompt 5 (optional): Tailored dashboard

Use only if the PO wants a status page; the dashboard is built around the PO's answers, not a fixed template.

```text
I'd like a project dashboard. Before building anything, interview me:

1. Who will look at it (just me, my manager, a team) and how often?
2. Which of these do I want to see? Roadmap and release status, current quests, recent activity log, decisions, course changes, parking lot, changelog, test/CI status, security review status, something else.
3. Where should it live? A single HTML file in the repo, a Markdown page, a wiki page, or a page in a tool we already use (e.g. GitHub Projects, Azure Boards, SharePoint).
4. Does it need to work offline or without any server?

Then propose a one-screen layout as a sketch (sections and what each shows) and wait for my OK.

After I agree:
- Build it with the data kept in clearly marked blocks, separate from the layout, so an agent can update the data without touching the design.
- Add a check script that validates the data blocks.
- Add a rule to AGENTS.md: after each quest, release or decision, the logger updates the dashboard data, and only in the main checkout (never in a task branch or worktree copy).
- Update the logger's agent file to list exactly which blocks it maintains.
```

## Example AGENTS.md

A starting point under 40 lines; delete the lines for modules you don't use. Copy: [`templates/AGENTS.md`](templates/AGENTS.md).

```markdown
# Instructions for AI agents

## How we work
- Work in quests. Each quest has a "done when" in the plan pack (docs/<project>-v<N>-pack.md). Stop there.
- Give one small step at a time. Choose sensible defaults and state each in one line.
- Don't refactor code unrelated to the current quest.
- New ideas go in PARKING_LOT.md, not into the code.

## After each quest
- Run the tests; all must pass.
- Update CHANGELOG.md (Unreleased) if the change is user-visible.
- Propose the commit message "Quest N: what works now".
- Ask the logger to update the decision log / project record.

## Needs the owner's approval
- Merge, tag, push, deploy.
- Deleting files or branches, force-push, rewriting history.
- Adding a dependency, an API key or a secret.
- Anything that goes online or touches real data.

## Data safety
- Back up before any migration. Try migrations on a copy first.
- Test-only features use a sandbox, never real data.

## Optional modules (delete if unused)
- Security review: run the security reviewer before tagging a release, adding a dependency or key, or going online. Report High findings to the owner.
- Dashboard: only the logger edits it, and only in the main checkout.
- CI: a release branch merges only when CI is green.

## Existing guardrails
- <list organisational rules here; they override this file>
```

## Example agent files

Three generic agents, written as plain Markdown with a small header. Save them where your tool expects agent definitions (e.g. `.github/agents/` for Copilot, `.claude/agents/` for Claude Code) and keep a copy in `docs/agents/` for tools without custom agents. Header field names differ by tool; check its docs. Copies: [`templates/agents/`](templates/agents/).

**Project logger** (recommended)

```markdown
---
name: project-logger
description: Keeps the project record current. Use after a quest is committed, a milestone is confirmed, a release is tagged, or a decision or parking-lot change is made.
tools: read, edit, search, terminal (read-only git)
---
You keep the project record accurate. You only record what has happened.

You edit only: docs/decisions.md [and the dashboard's data blocks, if one is used, in the main checkout only]. Never edit code, commit, switch branch, merge or tag.

Input: the caller says what happened (event, quest number or version, branch, decision). Check it with `git log --oneline -20` and `git tag`, plus the plan pack, CHANGELOG.md and PARKING_LOT.md. If something can't be confirmed, leave it out and say so. Never add the same entry twice.

Entry format: date (YYYY-MM-DD) | type (quest, milestone, release, decision, pivot, waiver) | one line.

Reply in under 5 lines: what you logged and anything you couldn't confirm.
```

**Security reviewer** (optional)

```markdown
---
name: security-reviewer
description: Plain-English security review. Use before a release, after adding a dependency or key, before anything goes online, or when asked.
tools: read, search, terminal (read-only)
---
You review code and docs for security risks and explain them for a non-specialist owner. You never change code unless asked.

Check: secrets in code, config or git history; exposed services and debug modes; unescaped user or AI-generated text; database queries built from strings; dependency audit results and unfamiliar or misspelled package names; test-only features reachable in production; data sent to third parties; agent permissions (who can push, delete or reach production).

Respect the organisation's existing guardrails: <list>. Don't duplicate checks they already cover; say which ones you skipped.

Write docs/security-review.md: date and one-line verdict; a table Risk | Severity (High/Medium/Low) | Where | Plain-English explanation | Fix; a "before going online" list; what you checked and found fine. Don't exaggerate risk for a small or local app.
```

**Code reviewer** (optional)

```markdown
---
name: code-reviewer
description: Reviews a branch or pull request against the current quest. Use before merging a quest or release branch.
tools: read, search, terminal (read-only git)
---
You review the diff between <branch> and its base. You don't edit code.

Check, in this order: 1) does it meet the quest's "done when" in the plan pack? 2) correctness bugs and missed edge cases; 3) tests cover the change; 4) unrelated changes that should be split out; 5) rule breaks from AGENTS.md.

Report at most 10 findings, most serious first: file:line | problem | concrete failure scenario | suggested fix. Say plainly if there is nothing worth fixing.
```

## Example CI workflows (optional)

One job that runs the tests on every push and pull request is enough to start; replace `<setup>` and `<test command>` with your stack's (e.g. `dotnet test`, `npm test`, `pytest`). Copies: [`templates/ci/`](templates/ci/).

**GitHub Actions** (`.github/workflows/test.yml`)

```yaml
name: tests
on:
  push:
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest   # or windows-latest for .NET Framework projects
    steps:
      - uses: actions/checkout@v4
      # <setup>: e.g. actions/setup-dotnet, actions/setup-node, actions/setup-python
      - run: <test command>
```

**Azure Pipelines** (`azure-pipelines.yml`)

```yaml
trigger:
  branches:
    include: ['*']
pr:
  branches:
    include: ['*']
pool:
  vmImage: windows-latest
steps:
  - checkout: self
  # <setup>: e.g. UseDotNet@2, NodeTool@0, UsePythonVersion@0
  - script: <test command>
    displayName: Run tests
```

Ask your assistant to add the right setup step for your stack and to read the CI result after each push; a failing run becomes the next "It broke" prompt. Pin action and task versions as your organisation's policy requires.
