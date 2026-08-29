# Changelog

All notable changes to the claude-project-template plugin are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). This plugin follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.1] — 2026-06-05

### Fixed

- **Corrected the compaction rule in `CLAUDE.md.template`.** v0.2.0 said to run `/compact` when switching to an unrelated subproblem. That is the more expensive option: compaction re-reads the whole conversation it summarizes, while `/clear` costs nothing. The rule now directs `/clear` for unrelated work and reserves `/compact` for when the next task actually needs the history.

### Added

- **Compact instructions section** — a documented CLAUDE.md feature that steers what compaction preserves. Default keeps decisions, reasoning, task state, and open questions; drops file contents and tool output that are recoverable from disk.

## [0.2.0] — 2026-06-05

### Changed

- Rewrote `CLAUDE.md.template` against Anthropic's official CLAUDE.md guidance. Cut from 74 to ~35 lines of loaded content by removing rules Claude already follows by default (Edit-over-Write, batching tool calls, avoiding premature abstraction, root-cause debugging) — per the "would removing this cause a mistake?" test. Bloated files dilute the rules that matter.

### Added

- **Commands section** — test, build, lint, and run placeholders. Anthropic lists "bash commands Claude can't guess" as the highest-value CLAUDE.md content, and the template previously had none.
- **Environment and Gotchas sections** for project facts Claude cannot infer from code.
- Human-facing guidance in HTML comments, which Claude Code strips before loading — so the notes cost zero context while still helping whoever fills the file in.
- A single `IMPORTANT` marker on the doc-updating rule, the one most likely to be skipped. Emphasis only works when it's rare.
- Optional `@AGENTS.md` cross-tool portability instructions, noting that Windows should use the import rather than a symlink.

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
