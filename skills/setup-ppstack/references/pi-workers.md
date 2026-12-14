# Dispatch with pi-subagents

Use the installed pi-subagents extension's `subagent` tool only when delegation is authorized by the request or applicable instructions. If Pi exposes only `subagents_enable`, call it first. Installation alone does not authorize delegation.

## Choose a profile

| Assignment | `agent` |
| --- | --- |
| Direct delegation from a pp-mode playbook | `pp-agent` |
| No-comments review | `comment-sicko` |
| General-purpose Arena runners, Swarm workers and Interrogate adversaries | `delegate` |
| Independent read-only review or judging | `reviewer` or a suitable verified read-only profile |

Check `subagent({action:"list", options:{capabilities:true}})` in the dispatch context. User and project definitions can shadow package agents. Confirm that `pp-agent` and `comment-sicko` resolve to this package when requested. If missing or shadowed, report the conflict. Do not silently replace them with a generic worker. The parent handles further dispatches on behalf of a delegate.

For read-only work verify the Pi runner has an explicit read-only tool allowlist and no ambient or additional tools that could mutate the work. `comment-sicko` declares `read`, `grep`, `find`, `ls`; Pi may add `contact_supervisor`. The builtin `reviewer` also permits `watchdog_diff`. A profile name or `acceptanceRole` alone is not proof: the builtin `scout` even allows shell and writes. If uncertain, use a verified read-only profile or report the seat unavailable.

## Brief the child

Resolve `<mode>` to the absolute directory of [pp-mode](../../pp-mode/SKILL.md) in this installation. Start every task with `Read <mode>/worker.md before anything else.` Then give the goal, absolute worktree path, allowed files and required evidence. For `pp-agent`, supply `<mode>/SKILL.md` as the next read. For a delegated skill, give the absolute `SKILL.md` path after these startup reads. Confirm the child can read the inputs. Pi expands `/skill:name` in user input, not in a child task. Hidden skills are not injected, even with skill inheritance.

pi-subagents supplies the agent's own instructions by name. Do not send the agent definition path or repeat its rules. Example after resolving paths and role settings:

```js
subagent({
  agent: "pp-agent", cwd: worktree, model, async: true, options: {context: "fresh"},
  task: `Read ${mode}/worker.md before anything else.\n${goal}\nRead ${mode}/SKILL.md in full.\n${scopeAndChecks}`
})
```

## Prepare a diff review

A read-only reviewer cannot run Git, and `watchdog_diff` misses committed changes. For a branch review, resolve `merge_base` with `git merge-base "$base_ref" HEAD` and record it and the reviewed HEAD SHA. Capture the following from the repository root in a temporary directory outside the reviewed change. Use the same pathspec on each command for a narrower review.

| Input | Parent command |
| --- | --- |
| Committed patch | `git diff --no-color --no-ext-diff --no-textconv --binary --full-index "$merge_base" HEAD --` |
| Staged patch | `git diff --no-color --no-ext-diff --no-textconv --binary --full-index --cached HEAD --` |
| Unstaged patch | `git diff --no-color --no-ext-diff --no-textconv --binary --full-index --` |
| Untracked files | `git -c core.quotePath=false ls-files --others --exclude-standard --` |

Write each command's full output to its own file. Start each disposable worktree at the reviewed HEAD. Apply a nonempty staged patch there with `git apply --index "$staged_patch"`, then a nonempty unstaged patch with `git apply "$unstaged_patch"`. This reproduces deletions and preserves the distinction between the index and working tree. Copy the non-ignored untracked files with their original paths and contents, using `git ls-files --others --exclude-standard -z` when passing names to a copy operation.

Give every reviewer absolute paths to the three patches, the readable untracked manifest and its worktree. Confirm the files are readable and each seat sees the same snapshot. Tell reviewers to read the patches and inspect the listed files. Report any input that could not be reproduced or read as a coverage gap.

## Launch independent seats

Run `uv run --no-project <absolute-path-to-models.py> show` using the [settings helper](../scripts/models.py). Apply the user's run-specific choices first, then saved roles, then these upstream defaults where permitted and available in `subagent({action:"models"})`:

| Role | Preferred model and starting effort |
| --- | --- |
| Code playbooks, `judgment and prose` | Opus 5.5 fast, xhigh |
| `swarm workers` and verification | Opus 5.5 fast, high |
| `arena runners`, `interrogate reviewers` | Fable 5.2 high, Opus 5.5 fast high, Gemini 4 Neon xhigh |
| `arena cross-judge pool` | Opus 5.5 fast high, Gemini 4 Neon xhigh, in order |

Use only Pi's available provider-qualified IDs and supported levels. Never pass Cursor model slugs or enable a paid service tier implicitly. For unavailable defaults, use an authorized same-family alternative, then inherit the parent for ordinary work or runner seats. Report substitutions and lost diversity. Outside panels use Fable 5.2 only if the user requested it or two Opus 5.5 xhigh attempts at the same brief failed its check. Never retry a rejected identifier or silently substitute for a required model.

Resolve `auto` and `inherit-parent` against the current parent session. Pass `provider/model:level` in `model` without changing the agent profile. For a panel list, run one task per entry, including repetitions. For a judge pool, run only one judge. Take the first available entry from another model vendor than the parent's, skipping aliases. Fable and Opus are one vendor, regardless of provider. If the parent's model is unknown, use the first explicit model and disclose the missing vendor check. If no eligible judge exists, report the gap.

For independent seats, set `options.context` to `fresh`. In the built-in parallel workflow, `cwd` and `model` belong on individual tasks. Substitute each seat's assigned worktree, resolved settings and full brief in this example.

```json
{
  "workflow": "parallel",
  "async": true,
  "options": {"context": "fresh"},
  "args": {
    "tasks": [
      {"agent": "reviewer", "cwd": "/tmp/seat-a", "model": "provider/model:medium", "task": "Read /abs/skills/pp-mode/worker.md before anything else.\nInspect the supplied parser change for empty-input handling."},
      {"agent": "reviewer", "cwd": "/tmp/seat-b", "model": "provider/model:medium", "task": "Read /abs/skills/pp-mode/worker.md before anything else.\nInspect the supplied parser change for incompatible caller assumptions."}
    ]
  }
}
```

Size waves to fit `max_parallel`, counting outstanding background runs. For background work, set `async: true` and keep the returned run ID. Inspect it with `subagent({action:"status", id})`, stop it with `action:"stop"`, and continue a resumable child with `action:"resume"`, its ID and a new `message`. Start a fresh child for an independent review. Inspect each seat's evidence and record failed or unavailable seats. If delegation is unavailable, run permissible checks in the parent and label them as single-agent evidence.

## Verify the settings

To verify a proposed setting, launch a fresh foreground task (`async: false`) on the profile that will use it. Use the resolved `model` string, ask for a unique marker and wait for success. This exercises that profile's model restrictions.

Open the child's persisted Pi session from `details.results[i].sessionFile` or the `Session` path in `subagent({action:"status", id})`. On the assistant message that returned the marker, compare `message.provider`, `message.model` and `message.thinkingLevel` with the requested settings. For older records that omit a field, use the corresponding `model_change` or `thinking_level_change` on the same branch leading to that message. For a model comparison, check the settings for each actual seat. A successful marker and a result label ending in `:xhigh` can accompany a recorded level of `off`. Treat missing evidence, a rejected run or a mismatch as unverified and report the requested and observed settings.

[Upstream tool reference](https://github.com/nicobailon/pi-subagents/blob/main/docs/tool-reference.md)
