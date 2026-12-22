# ppstack

A lightweight, single-provider port of [pstack](https://github.com/cursor/plugins/tree/main/plugins/pstack) (`0.15.51`) packaged as portable Agent Skills with zero custom agent files.

## Design

- **Close to upstream `pstack`:** keeps the upstream `pp-mode` front door, 22 playbooks, `statechart`, helper scripts, and all 24 engineering principles (organized under [skills/pp-mode/references/principles/](skills/pp-mode/references/principles/) to keep top-level skill catalogs lean). See [UPSTREAM.md](UPSTREAM.md) for the exact delta.
- **Host-neutral skills + thin runtime adapters:** ships `skills/` only (no custom agent definitions). Runtime-specific delegation, transcript lookup, and workspace isolation are isolated behind [skills/pp-mode/references/runtime.md](skills/pp-mode/references/runtime.md), making it straightforward to add new host adapters without modifying upstream skills.
- **No built-in command collisions:** upstream `swarm` is named [`ppswarm`](skills/ppswarm/SKILL.md) to avoid colliding with hosts that ship a built-in `/swarm` command.
- **Single-provider friendly:** removes cross-vendor model comparisons (`arena`, `setup-ppstack`, `models.json`) and relies on fresh-context isolation plus each host's native model and concurrency settings.

## Installation

### Pi

```sh
pi install npm:pi-subagents
pi install git:github.com/JensenRay/ppstack
```

Start Pi or run `/reload`.

### Antigravity

Clone (or symlink) this repository into a plugins directory:

```sh
# Global
git clone https://github.com/JensenRay/ppstack.git ~/.gemini/config/plugins/ppstack

# Or workspace-only
git clone https://github.com/JensenRay/ppstack.git .agents/plugins/ppstack
```

Or register an existing local checkout via `plugins.json`:

```json
{
  "entries": [
    {
      "path": "/path/to/parent-directory",
      "include_only": ["ppstack"]
    }
  ]
}
```

### Other Agent Skills Hosts

Point your agent's skills directory or loader at `./skills` (or copy the skill folders you need).

## Usage

Invoke skills using your host's syntax (for example `/skill:<name>` or by naming the skill in your prompt):

```text
pp-mode: Empty CSV exports lose their headers. Reproduce the bug, delegate the fix, and verify it.
pp-help: Which workflow should I use to review a PR?
interrogate: Review this branch adversarially and prove any bug with a repro.
no-comments: Audit comments and workarounds on this branch.
ppswarm: Check every package under packages/ in parallel and return one report.
```

## Local Extensions

Custom skills live as standalone directories under `skills/` and are registered under `## Local Extensions` in [skills/pp-mode/SKILL.md](skills/pp-mode/SKILL.md):

- [`deslop`](skills/deslop/SKILL.md) — pre-commit AI slop cleanup (bundled since upstream relies on Cursor's external `cursor-team-kit`).
- [`frontend-design`](skills/frontend-design/SKILL.md) — UI layout, visual style, interaction, motion, and rendered verification rules.
