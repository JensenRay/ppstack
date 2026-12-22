# ppstack

A lightweight Pi port of [pstack](https://github.com/cursor/plugins/tree/main/plugins/pstack) (`0.15.51`), adapted for native [pi-subagents](https://github.com/nicobailon/pi-subagents) (`v0.91+`) with single-provider workflows and zero custom agent definitions.

## Installation

```sh
pi install npm:pi-subagents
pi install git:github.com/JensenRay/ppstack
```

Start Pi or run `/reload`.

## Design

- **Close to upstream `pstack`:** keeps the upstream `pp-mode` front door, 22 playbooks, 24 `principle-*` leaf skills, and core engineering skills intact for low-friction upstream syncs. See [UPSTREAM.md](UPSTREAM.md) for the exact delta.
- **Native `pi-subagents` only (`skills/` only):** registers no custom subagent files. Upstream delegation maps directly to built-in `pi-subagents` profiles (`worker`, `delegate`, `reviewer`, `scout`, `oracle`, plus `researcher` / `evidence-auditor` when `pi-web-access` is installed) via a single thin adapter in [skills/pp-mode/references/pi-subagents.md](skills/pp-mode/references/pi-subagents.md).
- **Single-provider friendly:** removes cross-vendor model comparisons (`arena`, `setup-ppstack`, `models.json`) and relies on fresh-context isolation (`reviewer` / `oracle`) plus native Pi settings (`~/.pi/agent/settings.json` or `.pi/settings.json`) for models, thinking levels, and concurrency:

```json
{
  "subagents": {
    "defaultThinking": "high",
    "agentOverrides": {
      "reviewer": { "thinking": "xhigh" }
    }
  }
}
```

Inspect live subagent mappings with `/subagents-models` and `/subagents-doctor`.

## Usage

```text
/skill:pp-mode Empty CSV exports lose their headers. Reproduce the bug, delegate the fix, and verify it.
/skill:pp-help Which workflow should I use to review a PR?
/skill:interrogate Review this branch adversarially and prove any bug with a repro.
/skill:no-comments Audit comments and workarounds on this branch.
```

## Local Extensions

Custom skills live as standalone directories under `skills/` and are registered under `## Local Extensions` in [skills/pp-mode/SKILL.md](skills/pp-mode/SKILL.md):

- `deslop` — pre-commit AI slop cleanup (bundled for Pi since upstream relies on Cursor's built-in `deslop`).
- `frontend-design` — UI layout, visual style, interaction, motion, and rendered verification rules.
