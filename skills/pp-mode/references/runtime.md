# Host Runtime Adapter (Pi & Antigravity)

`ppstack` runs on both **Pi** (with `pi-subagents` v0.91+) and **Antigravity**. Detect the active host from the tools exposed in this session and read the matching guide before delegating or reading transcripts:

- **Pi** (`subagent`, `subagent_status`, `subagent_workflow` are available): read [pi-subagents.md](pi-subagents.md).
- **Antigravity** (`invoke_subagent`, `define_subagent`, `run_workflow` are available): read [antigravity.md](antigravity.md).

## Role and capability map

| Abstract role / capability | Pi (`pi-subagents` v0.91+) | Antigravity |
| --- | --- | --- |
| **Writer** (code edits, fixes, refactors) | `worker` (`worktree: true` when isolated) | `invoke_subagent(TypeName="self", Workspace="share" \| "branch")` |
| **Delegate** (general task, probes, verification) | `delegate` (`worktree: true` when writing/probing) | `invoke_subagent(TypeName="self", Workspace="share")` or `run_workflow` |
| **Read-only reviewer / auditor** (`no-comments`, `how`, trail audit, blind judge) | `reviewer` (`context: "fresh"`) | `invoke_subagent(TypeName="research")` or read-only `define_subagent(EnableWriteTools=False)` |
| **Fast recon** | `scout` | `invoke_subagent(TypeName="research")` |
| **Second opinion / advisor** | `oracle` | `invoke_subagent(TypeName="research")` or read-only `define_subagent(EnableWriteTools=False)` |
| **Web / docs research** | `researcher` / `evidence-auditor` (with `pi-web-access`) | `search_web` or `research` subagent |
| **Parallel fan-out / pipeline** (`ppswarm`, `interrogate`, `eval`) | `subagent({ tasks: [...] })` or `subagent_workflow` | `run_workflow` (`parallel` / `pipeline` / `with_budget`) or parallel `invoke_subagent` (never call Antigravity's `swarm` tool unless the user explicitly invoked `/swarm`) |
| **Session transcripts & history** | `scripts/sessions.py` + `subagent_status({ view: "transcript" })` | `transcript.jsonl` / `transcript_full.jsonl` + built-in `conversations` skill + `run_workflow`'s `trajectory()` |
| **Checklist / waiting / visuals** | Session checklist | `update_steps`, `schedule`, `image-generator` |
| **Project-local skills dir** | `.pi/skills/` (user: `~/.pi/agent/skills/`) | `.agents/skills/` (user: `~/.gemini/config/skills/`) |
| **Skill invocation syntax** | `/skill:<name>` | Invoke by skill name in prompt (progressive disclosure) |

## Universal kickoff rule

Regardless of host, resolve `<mode>` to the absolute directory of [pp-mode](../SKILL.md). Start every delegated child prompt with:

```text
Read <mode>/worker.md before anything else.
```

Follow with the goal, scope, acceptance/proof criteria, and explicit absolute paths to any skill or reference files the child must read (`<mode>/SKILL.md`, `<mode>/references/principles/principle-<name>.md`, or `<skills-dir>/<skill>/SKILL.md`).

Single-provider independence comes from fresh child context and distinct review angles, not cross-vendor model switching.
