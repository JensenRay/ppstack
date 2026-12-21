# ppstack

## Installation

```sh
pi install npm:pi-subagents
pi install git:github.com/JensenRay/ppstack
```

Start Pi or run `/reload`.

## Subagents

`ppstack` registers two general-purpose subagents for Pi (`pi-subagents`) without imposing a fixed subagent pipeline. How subagents are assigned, sequenced, or combined is left entirely to the orchestrating agent.

- **`pp-worker`** (`agents/pp-worker.md`): general-purpose execution subagent (`read`, `grep`, `find`, `ls`, `bash`, `edit`, `write`, `contact_supervisor`) for investigating, implementing, fixing, refactoring, and testing tasks in a fresh context, returning its result directly.
- **`pp-reviewer`** (`agents/pp-reviewer.md`): read-only review subagent (`read`, `grep`, `find`, `ls`, `watchdog_diff`, `contact_supervisor`; no bash, no edits) for inspecting code, diffs, plans, or deliverables on demand in a fresh context.

## Convention Over Configuration

- Both agents set `model: inherit`, `advertise: true`, `async: true`, `defaultContext: fresh`, and `allowNestedSubagents: false`.
- Neither agent sets an empty `extensions:` field, so background child runs (`async: true`) preserve Pi's ambient extension discovery and load extension-registered model providers (such as `pi-antigravity`) along with their session hooks, while `tools` still enforces each agent's tool allowlist.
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

Use `/subagents-models`, `/agents`, `/resume`, and `subagent` natively.

## Usage

```text
/skill:pp-mode Fix empty CSV exports so headers are preserved and verify non-empty exports stay unchanged.
/skill:swarm Audit auth, billing, and exports in parallel, then combine into one report.
```

## Skills

| Skill | Purpose |
| --- | --- |
| `pp-mode` | Pure Master orchestration contract + 7 playbooks (`feature`, `bug-fix`, `refactor`, `perf`, `investigate`, `plan`, `pr`), without prescribing subagent routing |
| `swarm` | Pure Master parallel-slice orchestration via `pi-subagents`, without prescribing a fixed subagent pipeline |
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
