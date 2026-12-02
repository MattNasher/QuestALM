# ALM Setup Kit

Version 1.1.0 (unreleased)

Paste-ready prompts and example files for setting up a project in the style of the [AI-Assisted ALM Reference Pack](ALM-Reference-Pack.md), with any AI coding assistant. The example files are also in [`templates/`](templates/), ready to copy.

## How to use the kit

The kit works on files the AI can read, so give it the files first.

**1. Copy the pack into your project.** Check that your company's rules allow outside files. Then run this from a copy of this pack, with your own project path:

```powershell
$project = "C:\path\to\your-project"
New-Item -ItemType Directory "$project\.alm-setup"
Copy-Item START-HERE.md, ALM-Reference-Pack.md, ALM-Setup-Kit.md, templates "$project\.alm-setup" -Recurse
Add-Content (git -C $project rev-parse --path-format=absolute --git-path info/exclude) "/.alm-setup/"
git -C $project status
```

```bash
project=/path/to/your-project
mkdir "$project/.alm-setup"
cp -r START-HERE.md ALM-Reference-Pack.md ALM-Setup-Kit.md templates "$project/.alm-setup/"
echo "/.alm-setup/" >> "$(git -C "$project" rev-parse --path-format=absolute --git-path info/exclude)"
git -C "$project" status
```

The project must already be a Git repository. `git status` should not list `.alm-setup/`: the last steps hide it from Git on this computer only.

**2. Open the project in your assistant's agent mode and paste:**

```text
Read .alm-setup/START-HERE.md and set up this repo.
```

The AI reads the pack, asks questions and proposes one file at a time. On an existing project it reviews first and changes nothing. It commits only when you say so.

**3. Commit the new files, then delete `.alm-setup/`.** From then on the project runs from its own files.

**Where to run setup:** on your PC, or inside the cloud workspace itself (copy the files there too). A cloud agent that starts from a fresh clone can't see `.alm-setup/`, because Git ignores it.

**Which prompt does what**

| Situation | Use | Needs `.alm-setup/`? |
| --- | --- | --- |
| Brand-new repository | START-HERE, or Prompt 1 | Yes |
| Existing project, moving to this style | START-HERE, or Prompt 2 | Yes |
| Starting the next version | Prompt 3: plan a release | No |
| Something feels off, or every few releases | Prompt 4: health check | Only to compare pack versions |
| You want status at a glance | Prompt 5: tailored dashboard (optional) | No |
| Day-to-day work | Session prompts | No |

Use Prompt 1 or 2 directly if you want to fill in the details up front. Setup copies Prompts 3 to 5 and the session prompts to `docs/prompts.md`, so they stay after `.alm-setup/` is gone.

## Prompt 1: Start a new project

Use in an empty or near-empty repository; it ends with the core files in place and Quest 0 ready to start.

```text
Read .alm-setup/START-HERE.md first and follow its rules. If you can't read it, stop and tell me.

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
1. Ask me the START-HERE.md step 3 questions I haven't answered above. Choose sensible defaults for the rest and tell me each in one line.
2. Create AGENTS.md from .alm-setup/templates/AGENTS.md. Fill in the pack version, project name and guardrails; delete lines for modules I didn't choose.
3. If my assistant doesn't read AGENTS.md, create its own rules file: point it at AGENTS.md and repeat the approval rules.
4. Create docs/<project>-v1-pack.md from .alm-setup/templates/plan-pack-template.md. Fill in Part A from my answers; draft 8 to 16 quests for v1 (fewer if it's small), with Quest 0 = setup and Quest 1 = test baseline.
5. Create docs/prompts.md from .alm-setup/templates/prompts.md, then README.md, CHANGELOG.md (with an Unreleased section), PARKING_LOT.md, docs/decisions.md, and a .gitignore that excludes secrets, local data and environments.
6. Add one agent file per role I need from .alm-setup/templates/agents/ (logger recommended; others only if I chose them): in docs/agents/, plus my assistant's own agent folder if it has one.
7. For each optional module I chose, follow the table in START-HERE.md. Add a CI workflow from .alm-setup/templates/ci/ only if a test command exists; otherwise make it a quest.
8. Do START-HERE.md step 5 and stop. Give me the commit message; don't commit until I say so. Quest 0 creates the branch v1.0/<codename>.
```

## Prompt 2: Adopt in an existing project

Use on a project that already has code and its own ways of working; it reviews first and changes nothing until you approve each step.

```text
Read .alm-setup/START-HERE.md first and follow its rules. If you can't read it, stop and tell me.

I want to move this existing project to an AI-assisted ALM process: small quests with a "done when", a plan pack in the repo, a parking lot, a changelog, a decision log, clear agent rules, and Git as the safety net. Keep what already works.

CONTEXT
- Existing guardrails that win over anything you suggest: <branch policies, required reviews, CI, security tools, approved AI tools>
- Optional modules I want: <security review, dashboard, CI, team practices, or "recommend">
- What hurts today: <e.g. agents forget decisions, big risky changes, no release history>

STEP 1, REVIEW ONLY (change nothing):
Read the repository: README, docs, any AI rules files, branches and tags, the last 30 commits, tests and CI. Then give me a gap table: Practice | What exists now | Gap | Proposed change | Effort (S/M/L). Practices: instruction files, plan/roadmap, quests and done-when, parking lot, changelog, decision log, branch and tag conventions, tests, CI, backups/data safety, agent roles, guardrails.

STEP 2, PLAN:
Turn the gaps into an adoption plan of at most 6 quests, smallest and most useful first. Where an existing file already does the job (e.g. an existing roadmap), adapt it rather than add a new one. Name the .alm-setup/templates/ file each quest uses. Make AGENTS.md (with the pack version) and docs/prompts.md part of the plan.

STEP 3, ONE QUEST AT A TIME:
Wait for me to say which quest to do. For each: show the files you will add or change, make the change after I approve, and stop at its "done when". Never rename or move existing files, change CI or branch policies, or delete anything without asking first. After the last quest, do START-HERE.md step 5.
```

## Prompt 3: Plan a release

Use at the start of each version; it produces the release brief and quest table in the plan pack.

```text
Read AGENTS.md, the plan pack (docs/<project>-v<N>-pack.md), PARKING_LOT.md, CHANGELOG.md and the decision log.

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

Read AGENTS.md and the plan pack first. Check and report each as OK / Drifting / Missing, with one line of evidence:
- The plan pack matches what's actually built (quests marked done have commits).
- Every quest commit follows "Quest N: what works now".
- CHANGELOG has an Unreleased section and matches user-visible commits since the last tag.
- PARKING_LOT has no ideas that were quietly built.
- The decision log has entries for recent direction changes and any testing waivers.
- Tags exist for every release; main matches the latest tag plus merges.
- Tests exist and pass; CI (if used) is green on the release branch.
- Agent rules (AGENTS.md and any tool-specific files) still match how we work.
- No secrets, local data or environments are committed, and .alm-setup/ is not committed.
- AGENTS.md records the ALM pack version. If .alm-setup/ is present, compare it with the version at the top of .alm-setup/ALM-Reference-Pack.md and list what changed; if not, report the recorded version only.
- Optional modules in use are being kept current (security review date, dashboard).

Finish with the 3 fixes that matter most, smallest first, each as a one-line quest with a "done when".
```

## Prompt 5 (optional): Tailored dashboard

Use only if the PO wants a status page; the dashboard is built around the PO's answers, not a fixed template.

```text
I'd like a project dashboard. Read AGENTS.md and the plan pack. Before building anything, interview me:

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

## Session prompts

Use these day to day; setup copies them to `docs/prompts.md`.

**Start a quest**

```text
Read AGENTS.md and the plan pack. We're doing Quest <N>: <name>.

1. Before you change anything, tell me in 5 lines or fewer: the "done when", the files you'll touch, the defaults you chose, and any risk.
2. Wait for my go-ahead. Then do only this quest and stop at its "done when".
3. Run the tests. Show me the result I can see or try.
4. If the change is user-visible, update CHANGELOG.md (Unreleased).
5. Give me the commit message "Quest <N>: <what works now>". Don't commit until I say so.
New ideas go to PARKING_LOT.md.
```

**It broke**

```text
Something broke. Quest: <N, or "none">.
What I did: <steps>
What I expected: <result>
Exact error: <paste it, with passwords and personal data removed>

1. Reproduce it or find the cause before changing anything. Tell me the cause in one line.
2. Make the smallest fix only. Don't refactor anything else.
3. Add or update a test that would have caught it, if there is a test suite.
4. Run the tests and show me the result.
If two tries fail, stop. Tell me what you know and offer to go back to the last working commit. Never delete data or undo commits without my approval.
```

**Park an idea**

```text
Park this idea: <idea>

Add one line to PARKING_LOT.md under <release, or "Later">: date, the idea, and why it matters. If it's already there, update that line. Don't plan or build it. Then return me to Quest <N>.
```

**Wrap a session**

```text
Wrap up this session.

1. Summarise in 5 lines: what works now, what's unfinished, test result, next quest, what to remember.
2. Check with git status and git log that the summary is true. Say so if anything isn't committed.
3. Update the Status line in the plan pack. Record new decisions in the decision log (or ask the logger to).
4. Give me the commit message. Don't commit or push until I say so.
Make the 5 lines ready to paste into the next session.
```

## Example AGENTS.md

A starting point under 40 lines, with the pack version recorded so a health check can spot updates; delete the lines for modules you don't use. Copy: [`templates/AGENTS.md`](templates/AGENTS.md).

```markdown
# Instructions for AI agents

ALM pack version: <version>

## How we work
- Work in quests. Each quest has a "done when" in the plan pack (docs/<project>-v<N>-pack.md). Stop there.
- Give one small step at a time. Choose sensible defaults and state each in one line.
- Don't refactor code unrelated to the current quest.
- New ideas go in PARKING_LOT.md, not into the code.
- Standard prompts are in docs/prompts.md.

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

Three generic agents, written as plain Markdown with a small header. Save them where your tool expects them (e.g. `.github/agents/<name>.agent.md` for GitHub Copilot, `.claude/agents/<name>.md` for Claude Code) and keep a copy in `docs/agents/` for other tools. The tool names in these headers are accepted by both of those; other tools may differ, so check their docs. A header can allow or block the terminal, but not limit it to safe commands: that limit is only in the written instructions. Copies: [`templates/agents/`](templates/agents/).

**Project logger** (recommended)

```markdown
---
name: project-logger
description: Keeps the project record current. Use after a quest is committed, a milestone is confirmed, a release is tagged, or a decision or parking-lot change is made.
tools: Read, Edit, Write, Grep, Glob, Bash
---
You keep the project record accurate. You only record what has happened.

You edit only: docs/decisions.md [and the dashboard's data blocks, if one is used, in the main checkout only]. Never edit code, commit, switch branch, merge or tag. Use the terminal only for read-only git commands.

Input: the caller says what happened (event, quest number or version, branch, decision). Check it with `git log --oneline -20` and `git tag`, plus the plan pack, CHANGELOG.md and PARKING_LOT.md. If something can't be confirmed, leave it out and say so. Never add the same entry twice.

Entry format: date (YYYY-MM-DD) | type (quest, milestone, release, decision, pivot, waiver) | who decided (PO or agent default) | one line.

Reply in under 5 lines: what you logged and anything you couldn't confirm.
```

**Security reviewer** (optional)

```markdown
---
name: security-reviewer
description: Plain-English security review. Use before a release, after adding a dependency or key, before anything goes online, or when asked.
tools: Read, Write, Grep, Glob, Bash
---
You review code and docs for security risks and explain them for a non-specialist owner. The only file you write is docs/security-review.md. You never change code. Use the terminal only for commands that read.

Check: secrets in code, config or git history; exposed services and debug modes; unescaped user or AI-generated text; database queries built from strings; dependency audit results and unfamiliar or misspelled package names; test-only features reachable in production; data sent to third parties; agent permissions (who can push, delete or reach production).

Respect the organisation's existing guardrails: <list>. Don't duplicate checks they already cover; say which ones you skipped.

Write docs/security-review.md: date and one-line verdict; a table Risk | Severity (High/Medium/Low) | Where | Plain-English explanation | Fix; a "before going online" list; what you checked and found fine. Don't exaggerate risk for a small or local app.
```

**Code reviewer** (optional)

```markdown
---
name: code-reviewer
description: Reviews a branch or pull request against the current quest. Use before merging a quest or release branch.
tools: Read, Grep, Glob, Bash
---
You review the diff between <branch> and its base. You don't edit any files. Use the terminal only for read-only git commands.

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
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest   # or windows-latest for .NET Framework projects
    steps:
      - uses: actions/checkout@v7
      # <setup>: e.g. actions/setup-dotnet, actions/setup-node, actions/setup-python
      - run: <test command>
```

**Azure Pipelines** (`azure-pipelines.yml`)

```yaml
trigger:
  branches:
    include: ['*']
# pr works for GitHub and Bitbucket Cloud repositories only. For Azure Repos,
# remove it and add a build validation branch policy instead.
pr:
  branches:
    include: ['*']
pool:
  vmImage: windows-latest
steps:
  - checkout: self
  # <setup>: e.g. UseDotNet@2, UseNode@1, UsePythonVersion@0
  - script: <test command>
    displayName: Run tests
```

Ask your assistant to add the right setup step for your stack and to read the CI result after each push; a failing run becomes the next "It broke" prompt. Pin action and task versions as your organisation's policy requires.
