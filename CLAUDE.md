# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A collection of four meta-skills for Claude Code (`.claude/skills/`).

## Deploying Skills

**Claude Code (local install):**
```bash
cp -r ./.claude/skills/autoresearch ~/.claude/skills/
cp -r ./.claude/skills/blueprint    ~/.claude/skills/
cp -r ./.claude/skills/deep-dive    ~/.claude/skills/
cp -r ./.claude/skills/reflect      ~/.claude/skills/
```

## Skill Pipeline

```
blueprint → deep-dive → [implementation] → autoresearch → reflect
```

| Skill          | Role                                                                | Invocation policy                               |
| -------------- | ------------------------------------------------------------------- | ----------------------------------------------- |
| `blueprint`    | Design doc generator — structured interview → `.md` blueprint file  | Implicit OK                                     |
| `deep-dive`    | Spec deepening — Socratic interview, 7-phase, updates existing docs | Implicit OK                                     |
| `autoresearch` | Autonomous skill optimization loop — eval → mutate → ratchet        | Explicit only                                   |
| `reflect`      | Session wrap-up and fix capture → `docs/solutions/`                 | Explicit (+ implicit on clear fix confirmation) |

## Skill Architecture

Each skill lives in `<platform>/skills/<name>/SKILL.md` with an optional `references/` subfolder. The `blueprint` skill also has `scripts/validate_blueprint_doc.py` for structural validation of generated docs.

### Key constraints per skill

**blueprint**
- Always run the validation script after generating a document: `python .claude/skills/blueprint/scripts/validate_blueprint_doc.py ./blueprint-<task-name>.md`
- Every blueprint **must** include a `skill-creator` section — the validator checks for this literal string.

**deep-dive**
- Default behavior when an existing spec/blueprint is found: **update it** (not create new). Only creates a new file when no related doc exists or user says `new`.
- Loads reference files lazily — only at the phase that needs them.

**reflect**
- Canonical storage: `docs/solutions/<category>/<id>.md` (categories: `bug-fix`, `pattern`, `tool-usage`, `architecture`, `workflow`)
- `docs/solutions/index.json` is a **derived artifact** — always rebuild from all solution docs after any write, never append manually.
- Never modifies `CLAUDE.md`, `AGENTS.md`, `SKILL.md`, or anything under `.claude/`, `.agents/`, `.codex/`.

**autoresearch**
- Requires these permissions in `.claude/settings.json` to run autonomously (already set for this repo):
  ```json
  { "permissions": { "allow": ["Edit(.claude/skills/**)", "Write(.claude/skills/**)" ] } }
  ```
- Uses git as a ratchet: commit every mutation, `git reset --soft HEAD~1` on discard.
- Output folder: `autoresearch-<skill-name>/` — add to `.gitignore`.
- Branch convention: `autoresearch/<skill-name>`.

## Reference Files

Each skill's `references/` folder contains guidance that the skill loads lazily at runtime:

- `blueprint/references/document-template.md` — section-by-section output template
- `blueprint/references/design-principles.md` — agent structure rules, validation patterns
- `autoresearch/references/eval-guide.md` — binary / comparative / fidelity eval types
- `autoresearch/references/mutation-guide.md` — L1/L2/L3 mutation levels, stop conditions
- `autoresearch/references/execution-guide.md` — run harness patterns
- `deep-dive/references/reviewer-checklist.md` — 5-dimension spec review criteria (Completeness / Consistency / Clarity / Scope / Feasibility)
