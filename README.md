# claude-project-template

Start every project the same clean way. A Claude Code plugin that scaffolds a consistent documentation set at the start of any new project — so every project has the same shape, and Claude follows the same operating rules across all of them.

Works for devs, vibecoders, designers, anyone who wants their projects to stop sprawling.

## What it does

When you start a new project (or just say "set up the docs" in an empty folder), the plugin auto-fires and writes ten standard files to the project root:

| File            | Purpose                                                                |
|-----------------|------------------------------------------------------------------------|
| README.md       | GitHub-facing intro, install, usage.                                   |
| CLAUDE.md       | Opinionated operating rules for Claude in this repo (see below).       |
| SPEC.md         | Goals, non-goals, scope, constraints, success criteria.                |
| TASKS.md        | Living task board (Now / Next / Later / Done) — Claude updates it.     |
| ROADMAP.md      | Milestones and phases. No daily detail.                                |
| CHANGELOG.md    | Keep-a-Changelog format with an Unreleased section at top.             |
| CONTRIBUTING.md | Commit conventions, branch rules, PR checklist.                        |
| DECISIONS.md    | ADR-lite log: context, decision, consequences.                         |
| .gitignore      | Sensible defaults — generic, node, or python flavor.                   |
| LICENSE         | Placeholder; you pick the license.                                     |

It asks for a project name, one-line description, and `.gitignore` flavor, then writes everything. It will never overwrite an existing `CLAUDE.md` or `README.md` — if it sees them, it asks how to proceed.

## Why

Two problems this solves:

1. **Doc drift between projects.** Every personal project ends up with a slightly different layout. Scope lives in a different file each time, decisions go uncaptured, tasks get re-explained to Claude every session. This makes them all the same.
2. **Token waste.** Long Claude sessions burn context on context — re-explaining what you're building, where things live, what rules apply. Putting durable state in `TASKS.md` and operating rules in `CLAUDE.md` means each new session starts from a tight, known baseline instead of from scratch.

## The CLAUDE.md defaults

The shipped `CLAUDE.md` is opinionated. Soften per project where it doesn't fit. Sections:

- **Token efficiency** — `/compact` at natural boundaries, prefer Edit over Write, no tool-call narration, batch parallel calls, use `TASKS.md` for durable state.
- **Documentation discipline** — update `TASKS.md` and `CHANGELOG.md` Unreleased after every meaningful change; add `DECISIONS.md` entries for non-obvious choices.
- **Git & quality gates** — run tests before commits; never `--no-verify`; never commit without explicit ask; one logical change per commit.
- **Scope discipline** — ask before any work not literally in the task; out-of-scope ideas go to `TASKS.md` → Later, never inline.
- **Tone & writing** — clarity, concision, comfortable tone; no AI-flavored tells ("Certainly!", "Let me…", em-dash tics, unsolicited apologies).

## Install

In Claude Code:

```sh
# From this GitHub repo
/plugin marketplace add Utopia5327/claude-project-template
/plugin install claude-project-template
```

Or install from a local clone:

```sh
/plugin install /path/to/claude-project-template
```

Restart Claude Code after installing, then verify with `/plugin list`.

## Use

In any empty or near-empty folder:

```
starting a new project — call it foo, it's a small tool for X
```

The skill auto-triggers on phrases like "new project", "scaffold project docs", "init docs", "set up documentation", "bootstrap a repo". You can also invoke it explicitly with `/project-template`.

## Customize

Templates live in [skills/project-template/assets/](skills/project-template/assets/). Edit them to change the defaults — every future scaffold uses the edited versions. The only auto-substituted placeholders are `{{PROJECT_NAME}}`, `{{ONE_LINE_DESCRIPTION}}`, and `{{DATE}}`. Anything else in `{{...}}` form (e.g. `{{INSTALL_COMMAND}}`) is left as a TODO for you to fill in per project.

## License

[MIT](LICENSE).
