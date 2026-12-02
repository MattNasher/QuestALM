# AI-Assisted ALM Reference Pack

A tool- and stack-agnostic framework for building software with AI coding agents (GitHub Copilot, Claude Code or others), using Git and an agentic workflow.

## What's here

| File | What it is |
| --- | --- |
| [START-HERE.md](START-HERE.md) | Instructions the AI follows to set up a repository |
| [ALM-Reference-Pack.md](ALM-Reference-Pack.md) | The framework: principles, roles, the cycle, phases, version control, agent setup, governance, optional modules, pitfalls |
| [ALM-Setup-Kit.md](ALM-Setup-Kit.md) | How to give the pack to your AI, paste-ready prompts and example files |
| [templates/](templates/) | Copy-ready files: `AGENTS.md`, plan pack, standard prompts, agent definitions, CI workflows |
| [CHANGELOG.md](CHANGELOG.md) | Version history of this pack |

## Quick start

1. Read the **Core principles** and **The cycle at a glance** in the reference pack (10 minutes).
2. Copy the pack into your project as `.alm-setup/` (the setup kit has the commands).
3. Open your project in your AI assistant's agent mode and paste: `Read .alm-setup/START-HERE.md and set up this repo.`
4. Commit the files it creates with you, then delete `.alm-setup/`.

## Maintaining this pack

This repo follows its own process: changes are listed in `CHANGELOG.md` under `Unreleased`, and versions are tagged `vX.Y.Z`. Keep both main documents free of references to any specific project, person or organisation; project-specific notes belong in that project's own repository.
