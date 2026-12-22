# Upstream Alignment & Delta

- **Upstream source:** `cursor/plugins` → `pstack` (`0.15.51`)
- **Pi subagents target:** `pi-subagents` `v0.91+` (nine built-in tools + native builtin agents)

## Architecture (3 Layers)

1. **Upstream mirror (`skills/`):** retains upstream directory layout, 22 playbooks, 24 `principle-*` leaf skills, and helper scripts (`watch-pr`, `sessions.py`, `worktree-audit.sh`) with minimal edits.
2. **Thin Pi adapter (`skills/pp-mode/references/pi-subagents.md`):** single source of truth for `pi-subagents` v0.91 tool usage, native agent mapping (`worker`, `delegate`, `reviewer`, `scout`, `oracle`, `researcher`, `evidence-auditor`), diff review prep, and native Pi settings.
3. **Local extensions:** standalone skill folders (`skills/deslop/`, `skills/frontend-design/`) indexed under `## Local Extensions` in `skills/pp-mode/SKILL.md`.

## Removed from Upstream

- `agents/` (`pp-agent`, `comment-sicko`): replaced by native `pi-subagents` roles (`worker`/`delegate` with `worker.md` kickoff; `reviewer` with `skills/no-comments/references/comment-sicko.md`).
- `skills/setup-ppstack/` (and `scripts/models.py`): removed cross-vendor model setup; use Pi's native `settings.json` (`subagents.*`) and `/subagents-models`.
- `skills/arena/`: removed multi-model bakeoff / cross-vendor judging.
- `skills/ketchup-video/`: removed subtitled slide-video generator.
- `skills/make-bot-ui/`: removed Cursor/Grok-Bot-specific webhook UI skill.

## Local Extensions Added

- `skills/deslop/` — bundled pre-commit slop cleanup (upstream assumes Cursor's built-in `deslop`).
- `skills/frontend-design/` — UI design, motion, and rendered verification standards.

## Adapted Upstream Files (Delta Checklist for Future Syncs)

Only the files below carry Pi / single-provider edits; all other upstream skills remain untouched:

- `skills/pp-mode/SKILL.md` — native agent routing, link to `references/pi-subagents.md`, single-provider second-opinion rule, bundled `deslop` trigger, `## Local Extensions` section.
- `skills/pp-mode/references/pi-subagents.md` — Pi v0.91 thin adapter.
- `skills/pp-mode/playbooks/{feature,bug-fix,refactoring,hillclimb,perf-issue,autopilot-full,autonomous-run,session-pickup,shipping,opening-a-pr,eval}.md` — native agent names, v0.91 `subagent_status` syntax, bundled `deslop`, removed `arena` / cross-vendor judge.
- `skills/no-comments/SKILL.md` & `references/comment-sicko.md` — dispatch via fresh native `reviewer`.
- `skills/{architect,blast-radius,figure-it-out,how,interrogate,no-prose,recall,show-me-your-work,swarm,teach}/SKILL.md` — link to `pi-subagents.md`, remove `arena` / cross-vendor / `pp-agent` references.
- `skills/pp-help/SKILL.md` & `references/recipes.md` — reflect active skill table and native Pi settings.
