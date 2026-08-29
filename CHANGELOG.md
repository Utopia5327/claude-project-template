# Changelog

All notable changes to the claude-project-template plugin are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). This plugin follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] — 2026-06-05

### Changed

- Rewrote `CONTRIBUTING.md.template` for teams committing via GitHub Desktop and opening PRs on github.com — dropped CLI examples, added GUI-specific field guidance (Summary vs Description, PR title vs description, pre-PR checklist).
- Trimmed the git section of `CLAUDE.md.template` to reflect a human-driven git workflow: Claude drafts commit messages and PR bodies on request but does not run `git commit`, `git push`, or state-changing git commands. Full commit/PR conventions now live in CONTRIBUTING.md instead of being duplicated in both files.

## [0.1.1] — 2026-06-05

### Changed

- **Breaking:** renamed the internal skill from `project-doc-scaffold` to `project-template` so the slash command (`/project-template`) matches the plugin name shown in the UI. Auto-trigger behavior is unchanged. If you installed v0.1.0, hit "Update" in the plugin panel.

## [0.1.0] — 2026-06-05

### Added

- Initial plugin release.
- `project-doc-scaffold` skill that auto-triggers on new-project phrases and writes ten standard docs to the project root.
- Template assets for README, CLAUDE.md, SPEC, TASKS, ROADMAP, CHANGELOG, CONTRIBUTING, DECISIONS, LICENSE.
- Three `.gitignore` flavors: generic, node, python.
- Opinionated CLAUDE.md defaults covering token efficiency, doc discipline, git gates, scope discipline, and tone.
