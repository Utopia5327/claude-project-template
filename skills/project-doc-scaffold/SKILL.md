---
name: project-doc-scaffold
description: Scaffold a consistent documentation set (README, CLAUDE.md, SPEC, TASKS, ROADMAP, CHANGELOG, CONTRIBUTING, DECISIONS, .gitignore, LICENSE) at the start of a new project. Use this skill whenever the user is starting a new project, bootstrapping a repo, initializing project docs, setting up a project skeleton, or asks for any subset of these files — even casually ("let's spin up a new project", "I'm starting something new", "make me a fresh repo", "set up the docs"). Also trigger when the user is in an empty or nearly-empty directory and asks Claude to "get this set up" or similar. Don't wait for the user to name the files explicitly — proactively offer this skill whenever a fresh project is being kicked off, because consistent docs from day one is the whole point.
---

# project-doc-scaffold

## What this does

Creates a standard set of markdown documentation files at the root of a project so every project the user starts has the same shape and the same operating rules for Claude. The goal is two-fold:

1. **Consistency** — the user and Claude always know which file holds which kind of information (scope in SPEC, ongoing tasks in TASKS, decisions in DECISIONS, history in CHANGELOG, etc.).
2. **Operating discipline** — CLAUDE.md ships with strong defaults that reduce token waste and keep sessions coherent (compacting at natural boundaries, updating TASKS continuously, running tests before commits, etc.).

The user can edit any file afterward. The skill is a starting point, not a straitjacket.

## When to run

Trigger as soon as it's clear the user is starting fresh work — a new repo, a new product idea, a clean directory. Don't wait for the user to ask for "documentation" specifically; the prompt to start a project *is* the trigger.

**Do not silently scaffold** if the project root already contains `CLAUDE.md` or `README.md`. Instead, list what's already there and ask whether to:
- skip existing files and fill in just the missing ones, or
- write everything to a `docs-scaffold/` subdirectory for the user to merge by hand, or
- abort.

## Files this skill creates

All templates live under `assets/`. At runtime, copy each template into the project root, replacing placeholders.

| File           | Audience    | Purpose |
|----------------|-------------|---------|
| README.md      | humans      | What this project is, how to install/use. GitHub-facing. |
| CLAUDE.md      | Claude      | Operating rules for how Claude works in this repo. |
| SPEC.md        | humans      | Goals, non-goals, scope, constraints, success criteria. |
| TASKS.md       | both        | Living task board (Now / Next / Later / Done). Claude updates continuously. |
| ROADMAP.md     | humans      | Milestones / phases with rough timing. No daily detail. |
| CHANGELOG.md   | humans      | Keep-a-Changelog format. Unreleased at top. |
| CONTRIBUTING.md| humans      | Commit conventions, branch rules, PR checklist. |
| DECISIONS.md   | both        | ADR-style log: context, decision, consequences. |
| .gitignore     | tooling     | OS/editor/env/build defaults. Flavor: node / python / generic. |
| LICENSE        | humans      | Placeholder — user picks license themselves. |

## Runtime flow

Follow these steps in order. The user can interrupt or override at any point.

### 1. Gather inputs

Ask the user (in one combined question if possible) for:
- **Project name** — used as the README title and in placeholders. If the directory has a sensible name already, propose it as the default.
- **One-line description** — a single sentence on what this project is. This goes into README and SPEC. If the user can't articulate it yet, that's fine — write `TODO: one-line description` and move on; they'll fill it in.
- **.gitignore flavor** — `node`, `python`, or `generic` (default `generic`).

If the user already gave any of these in their opening message, don't re-ask — just confirm.

### 2. Detect collisions

Before writing anything, check whether `CLAUDE.md` or `README.md` already exists in the project root. If either does, surface that and ask how to proceed (see "When to run" above). If neither exists, also report any other files from the list that already exist so the user knows what will be skipped.

### 3. Confirm the file list

Show the user the exact list of files you're about to create and where. Ask `create these? (y / n / edit)`. If `edit`, let them drop files or add notes; honor their choices.

### 4. Write the files

For each template in `assets/`:
- Read the template.
- Substitute placeholders:
  - `{{PROJECT_NAME}}` — the project name.
  - `{{ONE_LINE_DESCRIPTION}}` — the one-line description.
  - `{{DATE}}` — today's date in `YYYY-MM-DD`.
- Write to the project root with the final filename (drop the `.template` suffix).
- **Skip any file that already exists.** Never overwrite without explicit confirmation.

For `.gitignore`, pick from `assets/gitignore/{flavor}.gitignore`. For `LICENSE`, copy the placeholder — do not pick a license for the user.

### 5. Report

Print a short summary:
- Files written (with paths).
- Files skipped (with reason: "already existed").
- A 2-3 line next-steps block, e.g.:
  > Next: edit SPEC.md to define scope (goals + non-goals), then ask me to populate TASKS.md from it. CLAUDE.md has the operating rules I'll follow — skim it and soften anything that doesn't fit this project.

## Why the defaults in CLAUDE.md are opinionated

The rules in `assets/CLAUDE.md.template` are the user's general working preferences for any project: terse responses, durable state in TASKS rather than re-explained context, /compact at boundaries, real root-cause fixes over symptom patches, no unrequested commits, no scope creep. Ship them as defaults because re-deciding these every project wastes time. The user can soften any rule per project after the fact.

## Substitution and placeholder rules

- Only the three placeholders above (`{{PROJECT_NAME}}`, `{{ONE_LINE_DESCRIPTION}}`, `{{DATE}}`) are substituted automatically.
- Anything else in `{{...}}` form inside the templates is a literal TODO for the user to fill in (e.g. `{{GITHUB_URL}}`, `{{INSTALL_COMMAND}}`) — leave it as-is.
- Do not invent install commands, license choices, or tech stack details. The templates are intentionally generic.

## When to skip this skill

- The project already has CLAUDE.md and TASKS.md — the structure is already in place; don't re-scaffold. Suggest editing the existing files instead.
- The user is doing a one-off script, not starting a project — scaffolding 10 files for a 20-line script is overkill. Ask first if you're unsure.
- The user explicitly says "just the code, no docs" — respect that.
