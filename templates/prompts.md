# Standard prompts

Paste a prompt into your AI assistant and fill in the angle-bracket fields. Those fields are meant to stay in this file.

## Session prompts

Use these day to day.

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

## Plan a release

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

## Health check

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

## Tailored dashboard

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
