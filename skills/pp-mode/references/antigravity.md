# Dispatch on Antigravity

Thin Antigravity adapter for `ppstack`. Use native Antigravity tools directly when delegation or orchestration is needed.

## Native tools

- **Single or few independent subagents:** `invoke_subagent` (background by default; reactive wakeup delivers results automatically—never poll in a loop). Use `send_message` to continue an existing subagent and `manage_subagents` (`list` / `kill`) for cleanup.
- **Custom read-only specialists:** `define_subagent` with `EnableWriteTools: false` (e.g., to define a strict read-only `comment-sicko` or blind `judge` reviewer for the current conversation), then launch with `invoke_subagent`.
- **Batch fan-out, staged pipelines, or structured aggregation:** `run_workflow` (Python script with `agent`, `parallel`, `pipeline`, `phase`, `with_budget`, `tokens_used`, `trajectory`). Read Antigravity's built-in `run-workflow` skill before writing non-trivial workflow scripts.
- **Built-in `/swarm` guard:** **Never** call Antigravity's `swarm` tool unless the user explicitly invoked `/swarm` or the conversation already has an active swarm. Use `invoke_subagent` or `run_workflow` for normal `ppstack` fan-out (`ppswarm`, `interrogate`, `eval`, `recall`).
- **Progress, timers, visuals:** use `update_steps` to track playbook checklists, `schedule` for timed/recurring waits (never shell `sleep`), `search_web` for external docs, and `image-generator` when a diagram/sketch helps (`teach`).

## Native subagent and workspace selection

| Task | Tool & profile | Workspace mode |
| --- | --- | --- |
| Code implementation, bug fixes, refactors, verification runs | `invoke_subagent(TypeName="self", Role=...)` | `inherit` for a single writer; `share` (or `branch`) for isolated/concurrent writers |
| Read-only codebase exploration (`how`, `maintain-verification-skill`, recon) | `invoke_subagent(TypeName="research", Role=...)` | `inherit` (read-only sandbox, no network) |
| Strict read-only review (`no-comments` / `comment-sicko`, trail audit, blind grading, design second opinion) | `define_subagent(..., EnableWriteTools=False)` → `invoke_subagent` (or `TypeName="research"`) | `inherit` |
| Multi-angle adversarial probes (`interrogate`), multi-trial `eval`, large slice fan-out (`ppswarm`, `recall`) | `run_workflow` (`parallel` / `with_budget`) or parallel `invoke_subagent` | `share` (or `branch`) for writers/probes; `inherit` for read-only |

Note: `share` and `branch` workspaces created by subagents or `run_workflow` are ephemeral when killed or after workflow exit—integrate commits/patches or return them before ending the child.

## Brief the child

Resolve `<mode>` to the absolute directory of [pp-mode](../SKILL.md) and `<skills-dir>` to its parent `skills/` directory.

- Start every child prompt with `Read <mode>/worker.md before anything else.`
- Include the goal, scope, proof required, and explicit absolute paths for any skills or principle files to read (e.g., `<mode>/SKILL.md`, `<mode>/references/principles/principle-<name>.md`).
- For `no-comments`, define or launch a read-only reviewer (`EnableWriteTools: false` or `research`) and instruct it to read `<mode>/worker.md` first, then `<skills-dir>/no-comments/references/comment-sicko.md` in full, and audit the supplied diff/files without editing code.

## Prepare a diff review

Read-only subagents (`research` or `EnableWriteTools: false`) cannot mutate files and may not run git commands. For a branch review, generate clean patch files in the conversation scratch directory (`<appDataDir>/brain/<conversation-id>/scratch/`) from the repo root:

| Input | Parent command |
| --- | --- |
| Committed patch | `git diff --no-color --no-ext-diff --no-textconv --binary --full-index "$merge_base" HEAD --` |
| Staged patch | `git diff --no-color --no-ext-diff --no-textconv --binary --full-index --cached HEAD --` |
| Unstaged patch | `git diff --no-color --no-ext-diff --no-textconv --binary --full-index --` |
| Untracked files | `git -c core.quotePath=false ls-files --others --exclude-standard --` |

Pass the reviewer absolute paths to the generated patch files, untracked list, and repo files. For `interrogate`, launch probe agents in `Workspace="share"` (or `branch`) so they can run repro commands without touching the primary working tree.

## Models and budgets

- Default `Model` to `"inherit"` unless the user explicitly requested another tier. For high-fan-out mechanical tasks in `run_workflow` or `invoke_subagent`, `"flash"` or `"flash_lite"` can be used if appropriate.
- In `run_workflow`, wrap fan-out calls with `with_budget(..., max_agents=..., max_seconds=...)` when bounding cost matters.

## Session transcripts and history

Do not run `scripts/sessions.py` on Antigravity (that helper reads Pi's `~/.pi/agent/sessions/`). Instead:

- **Current conversation transcript:** read `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` (start with the compact file; check `transcript_full.jsonl` only for lines with `truncated_fields`). Inside `run_workflow`, use `await trajectory(...)` for earlier steps in the current conversation.
- **Prior conversations (`recall`, `session-pickup`, `automate-me`):** use Antigravity's built-in `conversations` skill to list and inspect workspace conversations and their transcripts.
- **Project-local skills:** write generated verification or mode skills under `.agents/skills/<skill-name>/SKILL.md` (user-global: `~/.gemini/config/skills/<skill-name>/SKILL.md`).
