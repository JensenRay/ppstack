# Upstream Alignment & Delta

- **Upstream source:** `cursor/plugins` → `pstack` (`0.15.51`)
- **Supported hosts:**
  - **Pi** (`package.json` → `pi.skills`) with `pi-subagents` `v0.91+`
  - **Antigravity** (`plugin.json` → native plugin) with `invoke_subagent`, `define_subagent`, `run_workflow`, `update_steps`, `schedule`, `conversations`

## Architecture (3 Layers)

1. **Upstream mirror (`skills/`):** retains upstream directory layout, 22 playbooks, `statechart`, and helper scripts (`watch-pr`, `sessions.py`, `worktree-audit.sh`) with minimal edits. The 24 upstream `principle-*` skills are stored under `skills/pp-mode/references/principles/principle-*.md` so Antigravity's top-level skill catalog stays compact.
2. **Dual-host thin adapter (`skills/pp-mode/references/`):**
   - `runtime.md` — automatic host detection and abstract role/capability map.
   - `pi-subagents.md` — Pi `v0.91+` tool and builtin-agent mapping.
   - `antigravity.md` — Antigravity subagent, `run_workflow`, transcript, and `/swarm`-guard mapping.
3. **Local extensions:** standalone skill folders (`skills/deslop/`, `skills/frontend-design/`) indexed under `## Local Extensions` in `skills/pp-mode/SKILL.md`.

## Renamed / Relocated from Upstream

- `skills/swarm/` → `skills/ppswarm/` (`name: ppswarm`): avoids name and tool collisions with Antigravity's built-in `/swarm`.
- `skills/principle-*/SKILL.md` (24 files) → `skills/pp-mode/references/principles/principle-*.md`: keeps top-level `skills/` to 34 actionable skills so Antigravity does not inject 24 leaf principle descriptions into every prompt.

## Removed from Upstream

- `agents/` (`pp-agent`, `comment-sicko`): replaced by host-native subagents (`worker`/`delegate` or `self` with `worker.md` kickoff; read-only `reviewer`/`research`/`define_subagent` with `skills/no-comments/references/comment-sicko.md`).
- `skills/setup-ppstack/` (and `scripts/models.py`): removed cross-vendor model setup; use native host model settings.
- `skills/arena/`: removed multi-model bakeoff / cross-vendor judging.
- `skills/ketchup-video/`: removed subtitled slide-video generator.
- `skills/make-bot-ui/`: removed Cursor/Grok-Bot-specific webhook UI skill.

## Local Extensions Added

- `skills/deslop/` — bundled pre-commit slop cleanup (upstream assumes Cursor's external `cursor-team-kit`).
- `skills/frontend-design/` — UI design, motion, and rendered verification standards.

## Adapted Upstream Files (Delta Checklist for Future Syncs)

Only the files below carry host / single-provider / path edits; all other upstream skills remain untouched:

- Root manifests & docs: `plugin.json`, `package.json`, `README.md`, `UPSTREAM.md`.
- `skills/pp-mode/SKILL.md`, `worker.md`, `references/{runtime,pi-subagents,antigravity}.md`, `references/principles/principle-explain-the-number.md`.
- `skills/pp-mode/playbooks/{feature,bug-fix,refactoring,hillclimb,perf-issue,autopilot-full,autonomous-run,session-pickup,shipping,opening-a-pr,eval,worktree-cleanup}.md`.
- `skills/ppswarm/SKILL.md`.
- `skills/no-comments/SKILL.md` & `references/comment-sicko.md`.
- `skills/{architect,automate-me,blast-radius,create-verification-skill,figure-it-out,how,interrogate,maintain-verification-skill,no-prose,recall,reflect,show-me-your-work,teach}/SKILL.md`.
- `skills/pp-help/SKILL.md` & `references/recipes.md`.
