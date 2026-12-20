# ppstack

## Installation

```sh
pi install npm:pi-subagents
pi install git:github.com/JensenRay/ppstack
```

Start Pi or run `/reload`.

## Architecture

- **Master** (main Pi chat): interacts with the user, clarifies scope, schedules work, and relays verdicts. Never reads source, executes work, inspects deliverables, or merges results.
- **`pp-worker`** (`agents/pp-worker.md`): executes one scoped assignment (investigate, design, implement, fix, test, or integrate) in a fresh context, saves its handoff to a managed artifact file (`outputMode: file-only`), and returns only the file reference.
- **`pp-reviewer`** (`agents/pp-reviewer.md`): read-only (`read`, `grep`, `find`, `ls`, `watchdog_diff`, `contact_supervisor`; no bash, no edits, no ambient extensions) in a fresh context. Inspects the delivery directly and returns structured `{ verdict: "pass" | "rework" | "blocked", summary, evidence }`.

**Single task:** `Master → pp-worker → pp-reviewer → Master` (on `rework`, loops back to `pp-worker` then a fresh `pp-reviewer`).

**Parallel tasks:** `Master → pp-worker (A, B, C) → pp-reviewer (A, B, C) → [all pass] → new pp-worker (D integrates) → pp-reviewer (D) → Master`.

## Convention Over Configuration

- Both agents set `model: inherit`, `advertise: true`, `defaultContext: fresh`, and `allowNestedSubagents: false`.
- No ppstack config file is required. To customize models, thinking levels, concurrency, or disable `pi-subagents` built-in agents, use native Pi / `pi-subagents` settings in `~/.pi/agent/settings.json` (or `.pi/settings.json`), e.g.:

```json
{
  "subagents": {
    "disableBuiltins": true,
    "defaultThinking": "high",
    "agentOverrides": {
      "pp-reviewer": { "thinking": "xhigh" }
    }
  }
}
```

Use `/subagents-models`, `/agents`, `/resume`, and `subagent({ action: "mission.list" | "worktree.cleanup" })` natively.

## Usage

```text
/skill:pp-mode Fix empty CSV exports so headers are preserved and verify non-empty exports stay unchanged.
/skill:swarm Audit auth, billing, and exports in parallel, then combine into one report.
```

## Skills

| Skill | Purpose |
| --- | --- |
| `pp-mode` | Master orchestration contract + 7 playbooks (`feature`, `bug-fix`, `refactor`, `perf`, `investigate`, `plan`, `pr`) |
| `swarm` | Parallel independent slices + reviewed integration via native `pi-subagents` workflows |
| `architect` | Design types, state ownership, and module boundaries before coding |
| `interrogate` | Adversarial review of a diff or design (proven findings only) |
| `blast-radius` | Downstream breakage analysis and safety proof |
| `tdd` | Failing-test-first bug fix workflow |
| `deslop` | Clean AI slop, unnecessary comments, risky suppressions, and workarounds |
| `typescript-best-practices` | TypeScript type-system and boundary patterns |
| `frontend-design` | UI layout, style, interaction, motion, visual parity, and rendered checks |
| `benchmark-checklist` | 7-point performance measurement audit |
| `technical-writing` | Clear technical documentation without AI slop |
| `teach` | Explain how code works and why it is built that way |
| `correct` | Turn recurring repo mistakes into structural guards |
| `verify-app` | Create or maintain a project-local `.pi/skills/verify-<app>/` verification skill |
| `in-your-own-words` | Restate your understanding of the user's goal and problem before acting |
| `sharpen` | Deepen a task and rewrite the prompt before sending it |
| `reframe` | Surface expert terminology from adjacent fields and rewrite the project description |
| `bro` | Restate the last reply in plain human language with no jargon |
