# Start here: set up a repository

For the AI assistant. The owner has copied this folder into their repository as `.alm-setup/` and asked you to set the repository up. Follow the steps in order.

Everything here is reference material. Files in `.alm-setup/templates/` are blanks to fill in, not rules for you to follow yet (including `templates/AGENTS.md`). The organisation's own rules, and the repository's existing rules, win over this folder. If START-HERE and a prompt in the kit differ, START-HERE wins.

## Rules for the whole setup

- Change nothing until the owner answers your questions (step 3).
- Show each new file in full, or each edit as before and after, and wait for a yes before you write it. One file at a time. Approving a plan or a quest does not approve its files. If the owner says one yes covers several files, that counts for those files only.
- Never overwrite, rename, move or delete an existing file without asking.
- Commit only when the owner says so. Never push, merge or tag without approval.
- Never edit, stage or commit anything inside `.alm-setup/`.
- Never put secrets, personal details or invented facts in a file. If you don't know something, ask or write "TBD".

**Stop and ask the owner if:**

- you can't read one of the files in step 1;
- the folder isn't a Git repository, or it has uncommitted changes;
- `.alm-setup/` shows up in `git status` (it should be ignored through `.git/info/exclude`);
- an existing rule tells you to touch anything outside this repository folder;
- a company rule seems to clash with this process, or may forbid outside files;
- a new file you planned would replace an existing one (suggest an edit instead);
- a step needs a new dependency, a secret, or anything online.

## Step 1: Read

1. `.alm-setup/ALM-Reference-Pack.md`: Core principles, Version control conventions, Agentic workflow setup, Optional modules and Starter kit. Note the version number at the top (record the number only, e.g. 1.1.0).
2. `.alm-setup/ALM-Setup-Kit.md`: How to use the kit, then Prompt 1 or Prompt 2 (step 2 says which).
3. Any AI rules and plans already in the repository. Treat old plans as history unless the owner says otherwise.

Say in one line which files you read and the pack version.

## Step 2: Choose a path

Look at the repository with read-only commands. Tell the owner which path fits and why.

| What you find | Path |
| --- | --- |
| No code, or only a README, licence or .gitignore | **New** |
| Any code, or an existing way of working | **Existing** |

## Step 3: Ask

Ask these together, with your suggested default for each, and wait. Skip any the owner has already answered. "Defaults" as a reply accepts your suggestions, except question 4, which needs a real answer. These replace the questions in Prompts 1 and 2.

1. What is the project, and who is it for?
2. Which stack and hosting? (New path only. On the existing path, state what you found.)
3. Which data must never be lost?
4. Which company rules apply (branch policies, approved tools, data rules)? Are outside files like these allowed?
5. Which AI tools will work here?
6. Which optional modules: security review, dashboard, CI, team practices? If unsure, suggest CI only.
7. How do you like to work (step size, shell, level of detail)?
8. New path: where will the repository be hosted, and what is the first version's codename? Existing path: what hurts today, and is there newer work on another branch or computer?

## Step 4, new path: create the files

Follow Prompt 1's list of files, in its order. If the repository has no commits, stay on the current branch: the setup files become its first commit. Create no branch during setup; Quest 0 does that. Use the repository's real main branch name everywhere. Scale the number of quests to the project (fewer than 8 is fine if it's small). Use these templates:

| Create | From `.alm-setup/templates/` | When |
| --- | --- | --- |
| `AGENTS.md` | `AGENTS.md` | Always. Fill in the pack version; delete unused module lines. If CI is chosen but not set up yet, say which quest adds it |
| `docs/<project>-v1-pack.md` | `plan-pack-template.md` | Always |
| `docs/prompts.md` | `prompts.md` | Always. Delete the dashboard prompt if not chosen |
| `README.md`, `CHANGELOG.md`, `PARKING_LOT.md`, `docs/decisions.md`, `.gitignore` | None; keep them short | Always |
| The tool's own rules file | None; point it at `AGENTS.md` | If the tool doesn't read `AGENTS.md` (see the tool table in the pack) |
| `docs/agents/project-logger.md` | `agents/project-logger.md` | Recommended |
| `docs/agents/security-reviewer.md` | `agents/security-reviewer.md` | Security review chosen |
| `docs/agents/code-reviewer.md` | `agents/code-reviewer.md` | Owner wants one |
| A copy in the tool's agent folder | The same agent file | If the tool supports agent files (see the kit) |
| CI workflow | `ci/github-actions-test.yml` or `ci/azure-pipelines.yml` | CI chosen **and** a test command and a Git host exist. Otherwise make it a quest |

If no dashboard is chosen, also remove mentions of it from the logger, the health check and `AGENTS.md`. When an agent file is copied to a tool folder, `docs/agents/` is the master: change that first, then the copies. A dashboard is never built during setup: make it a quest that uses the dashboard prompt. For team practices, list the settings for the owner to switch on.

## Step 4, existing path: review first

1. Do Prompt 2, step 1: read only, then show the gap table. Don't run the app or tests without asking. Include rules that name fixed paths, rules held only in one tool's file, and plans that disagree. Say which branches you could not see.
2. **Stop.** Wait for the owner's reply.
3. Do Prompt 2, step 2: a plan of at most 6 quests. `AGENTS.md` with the pack version, and `docs/prompts.md`, must be in it, in whichever order is most useful. Say where decisions about the setup itself get logged. **Stop** again.
4. Do one approved quest at a time, and suggest a commit after each. Use the template table above only for gaps. If an existing file already does the job, suggest a small edit to it instead.

## Step 5: Check and finish

1. Check that no `<angle-bracket>` blanks are left (except in `docs/prompts.md`, which keeps them), no project file relies on `.alm-setup/` (the health check may mention it), and `AGENTS.md` records the pack version.
2. Show `git status`. Nothing from `.alm-setup/` should be listed.
3. Suggest the files to commit and the message, e.g. "Plan: set up with the ALM pack" (new path), or "Quest N: what works now" (existing path, after each quest). On the existing path, suggest a branch if the repository's rules need one. **Stop.** Commit only when the owner says so.
4. After the commit, remind the owner to delete `.alm-setup/`. Delete it yourself only if asked.
5. Finish in 5 lines: what exists, what was skipped, the next quest, open questions, and what to say in a new session (e.g. "Read AGENTS.md and start Quest <next>").
