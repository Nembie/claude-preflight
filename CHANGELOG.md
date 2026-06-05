# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- New `safe-task` skill (`.claude/skills/safe-task/SKILL.md`) — guarded execution with phased plan, checkpoints, and hard stop conditions.
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CHANGELOG.md`.
- GitHub issue and pull request templates under `.github/`.
- Verification and usage sections in `README.md`.
- Worked example output in the `preflight` skill.

### Changed
- **Slash commands removed.** Both behaviors are now skills, invocable as `/preflight` and `/safe-task` (Claude Code resolves `/<skill-name>` to the matching skill). One install path via `npx skills add`, no manual command copy required.
- Renamed skill `preflight-task-analyzer` → `preflight` so it matches the `/preflight` trigger.
- Frontmatter compacted to the standard Claude Code format.
- `description` rewritten as trigger-first to improve auto-activation.
- Added `allowed-tools: Read, Grep, Glob, Bash` to keep skills read-only.
- `Stop Condition` strengthened to forbid Edit/Write on `Split Into Subtasks` and `Stop And Redesign` recommendations.

### Removed
- `.claude/commands/preflight.md` and `.claude/commands/safe-task.md` — superseded by skills of the same name.

### Fixed
- Install commands in `README.md` (wrong source paths, unclosed code block, copy-into-itself bug).

## [0.1.0]

### Added
- Initial `preflight-task-analyzer` skill.
- `/preflight` and `/safe-task` slash commands.
- Basic `README.md` and MIT license.
