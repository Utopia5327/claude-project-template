# Changelog

All notable changes to the claude-project-template plugin are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). This plugin follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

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
