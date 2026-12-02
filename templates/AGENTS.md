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
