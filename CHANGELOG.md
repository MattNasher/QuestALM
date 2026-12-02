# Changelog

## [Unreleased]
### Added
- `START-HERE.md`: what the AI reads and asks, separate new and existing repository paths, which template makes which file, and when to stop.
- Setup Kit: how to give the AI the pack through a Git-ignored `.alm-setup/` folder.
- Full session prompts: Start a quest, It broke, Park an idea, Wrap a session.
- `templates/prompts.md`, so a project keeps its prompts after `.alm-setup/` is deleted.
- Pack version line in the example `AGENTS.md`; the health check compares it.

### Fixed
- Agent headers now use tool names that GitHub Copilot and Claude Code both accept. The security reviewer can write its report.
- Tool table: current Copilot and Claude Code file paths and `AGENTS.md` support.
- CI examples: current checkout action, read-only permissions, `UseNode@1`, and a note that YAML `pr` triggers don't work on Azure Repos.

### Changed
- Prompts 1 to 5 use the pack, the templates and the project's own files.
- Replaced two project-specific example phrases with generic ones in the pack and the kit.

## [1.0.0] - 2026-12-02
### Added
- AI-Assisted ALM Reference Pack: principles, roles, cycle, phases, version control conventions, isolated workspaces, agentic workflow setup with a tool mapping (GitHub Copilot, Claude Code, others), governance, optional modules (security review, dashboard, CI, team practices), starter kit, pitfalls.
- ALM Setup Kit: five prompts (new project, adopt in an existing project, plan a release, health check, tailored dashboard), example AGENTS.md, three agent files, GitHub Actions and Azure Pipelines examples.
- `templates/` with copy-ready versions of the example files and a plan pack template.
