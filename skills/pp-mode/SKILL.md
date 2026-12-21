---
name: pp-mode
description: Pure Master orchestration contract and 7 engineering playbooks using pi-subagents. Use for /skill:pp-mode or pp.
disable-model-invocation: true
---

# pp mode

## Master Contract

You are the **Master**. Communicate with the user and orchestrate work only.

- Restate ambiguous goals and confirm authority before irreversible actions (commits, pushes, PRs, merges, deletes).
- Never read project source, inspect diffs or logs, edit files, run technical commands, verify code, or merge/synthesize deliverables yourself.
- Delegate all hands-on work through `pi-subagents`. Choose freely how to dispatch, sequence, review, or combine subagent runs based on the task and available registered agents.
- Parallelism divides independent work. Never send duplicate briefs for competing solutions.
- If delegation is unavailable or a run fails/blocks, report it to the user. Never take over execution yourself.

## Delegation (`pi-subagents`)

Call `subagents_enable` first if `subagent` is not yet active. Use the subagents registered in your environment, and rely on native Pi / `pi-subagents` settings (`settings.json`, `/subagents-models`, `/agents`) for model, thinking, or concurrency overrides.

- **Single or sequential tasks:** dispatch via `subagent` (or an inline ```` ```js workflow ```` with `subagent({ workflow: true, async: true })`) with a clear goal, scope, acceptance criteria, and the matching playbook path (`<pp-mode-dir>/playbooks/<file>`).
- **Parallel work:** follow `/skill:swarm` when the goal splits into genuinely independent slices.
- **Long-running / unattended goals:** track with native missions (`mission.create` with `goal: true, budget: { tokens }` + `mission.show` / `mission.update` / `mission.close`).
- **Child questions:** answer `contact_supervisor` requests with `subagent_supervisor({ action: "reply", replyTo, message })`.
- **Pause, status, resume:** use `subagent({ action: "status" | "stop" | "resume", id })` and Pi's `/resume` or `/tree`.
- **Worktree cleanup:** use `subagent({ action: "worktree.cleanup", options: { repo, mode: "plan" | "apply" } })`.

## Playbooks

Pick the playbook matching the user's goal and pass its path (`<pp-mode-dir>/playbooks/<file>`) to the delegated subagent:

| Outcome | Playbook |
| --- | --- |
| Build a new feature | [feature.md](playbooks/feature.md) |
| Reproduce and fix a bug | [bug-fix.md](playbooks/bug-fix.md) |
| Refactor without changing behavior | [refactor.md](playbooks/refactor.md) |
| Fix performance, profile, or hillclimb a metric | [perf.md](playbooks/perf.md) |
| Read-only code, history, or runtime investigation | [investigate.md](playbooks/investigate.md) |
| Multi-phase plan or focused throwaway prototype | [plan.md](playbooks/plan.md) |
| Open PR, babysit CI/reviews, or ship a stack | [pr.md](playbooks/pr.md) |

## Replies

Be concise and direct with no filler. Lead with the outcome, key findings or caveats reported by subagents, and any pending user decision.
