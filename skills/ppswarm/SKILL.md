---
name: ppswarm
description: "Fan out N parallel workers over disjoint slices, drain them, and return one consolidated report. Use for /skill:ppswarm, 'ppswarm this', or parallel coverage, gauntlets, and exploration."
disable-model-invocation: true
---

# ppSwarm

Parallel batch fan-out for `ppstack`. On Antigravity, use `run_workflow` or parallel `invoke_subagent`—never call Antigravity's built-in `swarm` tool unless the user explicitly invoked `/swarm`.

## Start

Track these phases in the session checklist (`update_steps` on Antigravity).

1. Frame
2. Fan out
3. Aggregate
4. Report

## Phase A: Frame

1. State the done predicate and the artifact or report the run must return.
2. Choose the shape. Partition into disjoint slices (default), or run parallel attempts when exploring distinct approaches (declare `first pass`, `rank all`, or `best-of` before spawning).
3. Follow [Host runtime adapter](../pp-mode/references/runtime.md) for dispatch and native profiles on the active host (Pi: `delegate` / `worker` / `reviewer` / `scout`; Antigravity: `run_workflow` or parallel `invoke_subagent` with `self` / `research`).
4. Give each worker its own writable output when it writes. When workers verify or measure commits, each brief names the exact SHAs. A measurement brief also names the method (sample count, what one sample is, order). The worker records both in its result.

## Phase B: Fan out

- **On Pi:** launch ready slices with `subagent({ tasks: [...] })` (or `subagent_workflow` with `runs.all(...)` when dependent aggregation or steering is needed), setting each writer's `cwd` to its own worktree (`worktree: true` on a clean checkout). For a first-pass race, start separate background runs and stop remaining runs with `subagent_stop` once one satisfies the predicate.
- **On Antigravity:** launch ready slices with `run_workflow` (`parallel(...)`, wrapping with `with_budget` when needed) or parallel `invoke_subagent` calls (`Workspace="share"` or `"branch"` for writers; integrate edits before ending children). Never invoke the built-in `swarm` tool.

For a non-default branch, give the worker a worktree or checkout at the requested revision and include its absolute path in the brief. Preserve relevant uncommitted inputs when the task includes them.

Every brief stands alone. Include the goal, scope, exact slice or arm, how to verify, and what to report. Reports use `PASS`, `ISSUES`, or `BLOCKED` with evidence. A worker that can prove a defect reports `ISSUES` and lists every issue it can prove, not only the first.

Record a dropped worker and its exact failure. Run remaining slices. Where delegation is unavailable, run permissible checks locally and label them as single-agent evidence.

## Phase C: Aggregate

Read the terminal results. Drop a result that does not record the SHAs and method its brief names, and respawn that worker once. After a second miss, record a gap. A gap does not count as a pass. For coverage, every required slice needs a result. For a race, apply the selection rule declared up front. Use first pass, rank all, or best-of. Do not paste raw worker dumps.

## Phase D: Report

Return one consolidated in-chat report with a result table, issue one-liners, gaps or dropouts, and the race rule when used.
