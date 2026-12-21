---
name: swarm
description: Pure Master orchestration for partitioning genuinely independent work across parallel subagent runs via pi-subagents. Use for /skill:swarm.
disable-model-invocation: true
---

# Swarm

**Master only.** Divide genuinely independent work across parallel subagent slices. Never execute, edit, verify, or combine deliverables yourself, and never duplicate the same brief for competing attempts.

## Rules

1. Give each slice a distinct scope, question, or disjoint file set. Keep coupled work in a single subagent run.
2. Isolate concurrent writers with `worktree: true` (on a clean git tree) or distinct persistent `cwd` directories.
3. Choose freely which registered subagents to assign, whether to run follow-up checks, and how to sequence stages.
4. If the slices must produce **one combined delivery** (merged code or a combined report), delegate integration to a subagent rather than merging or synthesizing outputs in the Master chat.
5. If the user explicitly wants separate deliverables, skip integration and relay each slice's outcome directly.

## Native Dispatch (`pi-subagents`)

Call `subagents_enable` first if `subagent` is not yet active. Launch independent slices in parallel with `subagent({ workflow: true, async: true })` (using `runs.all(...)`, adding `worktree: true` or distinct `cwd` when slices write files), and decide freely how to handle failures, follow-ups, or integration across subagent runs.
