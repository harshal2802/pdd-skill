# PDD Skill — Development Notes

## What this repo is

A multi-provider PDD repo with a shared `core/` layer and provider adapters under `providers/`. The canonical homes are:

- `core/workflows/`
- `core/references/`
- `core/examples/`
- `core/metadata/`
- `providers/claude/`
- `providers/copilot/`
- `providers/codex/`
- `providers/antigravity/`

## Pre-PR checklist

Run these checks before opening a PR. The goal is to catch cross-file consistency gaps — the most common source of bugs in this repo.

### Workflow parity

- [ ] Every workflow in `core/metadata/workflows.json` has a matching file in `core/workflows/`
- [ ] Every workflow id maps to a Claude command, a Copilot prompt, and an Antigravity workflow
- [ ] Codex plugin manifest and `providers/codex/plugin/skills/pdd/SKILL.md` both exist
- [ ] `providers/antigravity/GEMINI.md` and `providers/antigravity/skills/pdd/SKILL.md` both exist

### File references resolve

- [ ] Every file in `core/references/` exists
- [ ] Copilot setup still covers `core/references/`
- [ ] Claude command references resolve
- [ ] Copilot prompt references resolve
- [ ] Antigravity setup still covers `core/references/`

### README consistency

- [ ] Root `README.md` mentions Claude, Copilot, Codex, and Antigravity
- [ ] Root `README.md` describes the `core/` + `providers/` split
- [ ] `providers/copilot/README.md` setup instructions use canonical paths

### Quick verify

```bash
bash tests/consistency.sh
bash tests/test-hooks.sh
```

## Conventions

- When adding a new workflow: update `core/metadata/workflows.json`, add the canonical file in `core/workflows/`, then add or update the provider wrappers that expose it
- Keep provider-specific files thin whenever possible; shared behavior belongs in `core/`
- Run `python3 scripts/render_workflow_tables.py` after changing workflow metadata, adapter doc metadata, Claude skill metadata, help metadata, principles metadata, routing metadata, status metadata, or provider command names. Claude, Copilot, and Antigravity workflow wrappers are rendered as full provider documents, not just partial generated blocks, so edit `core/` and re-render instead of editing them by hand.
- `tests/consistency.sh` now includes provider packaging smoke tests. If install surfaces change, make sure that script stays green.
- When a command or prompt references `references/`: write `references/<name>.md` in `core/workflows/` and let the render script translate it. The Claude version becomes `${CLAUDE_PLUGIN_ROOT}/core/references/<name>.md`, the Copilot version must have a `#file:` equivalent, and the Copilot and Antigravity setup instructions must include copying that file
- Claude command names: write the bare name (`pdd-review`) in anything the model reads, because the same file runs as `/pdd-review` when copied into `.claude/commands/` and as `/pdd-skill:pdd-review` from the plugin. Never write `/project:pdd-*`; Claude Code no longer has that form
- Rendered provider files are instructions for the model. Keep notes for maintainers out of them
- Copilot prompt frontmatter uses `agent: agent` (not `mode: "agent"`)
- Commit messages: imperative mood, describe the why not just the what
- Never add Co-Authored-By trailer to commits
- PDD project structure: all PDD artifacts live under `pdd/` (prompts, context, evals). Source code goes in `src/` (or user-chosen name). See `docs/migration.md` for migration from the old layout.
