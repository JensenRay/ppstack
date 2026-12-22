---
name: interrogate
description: "Use for \"interrogate\", \"adversarial review\", \"challenge this\", \"stress test this code\", \"find blind spots\", or \"tear this apart\". Adversaries try to break a change or design, and only findings proven by a run survive."
disable-model-invocation: true
---

# Interrogate

Adversaries try to break a change or a design. A finding survives only when a run proves it. Report the findings. Do not apply fixes.

## Frame

The scope is what the user names. Otherwise it is the branch diff from its merge base with the base branch, through the working tree. State the intent with the [in-your-own-words skill](../in-your-own-words/SKILL.md), from the user's message, the commits, and the PR description. Ask the user when the intent is unclear.

## Fan out

Follow [Pi subagents](../pp-mode/references/pi-subagents.md) to launch 1–3 fresh `delegate` adversaries in parallel via `subagent({ tasks: [...] })`, each with its own disposable worktree at the same reviewed HEAD and a distinct attack angle (e.g., edge cases/inputs, state/concurrency/lifecycle, caller/contract regressions). In each disposable worktree reproduce the scope's staged, unstaged and non-ignored untracked changes, including deletions. For a diff, [prepare the review inputs](../pp-mode/references/pi-subagents.md#prepare-a-diff-review) and give every seat the merge-base-to-HEAD patch, both local patches and the untracked manifest. For a design, supply the document and relevant source paths. Use `agent: "delegate"` so each adversary can run its own probes in its disposable worktree. Do not give it the user's checkout as a scratch space. Give each adversary the scope, intent, its focus angle, absolute input and worktree paths, and this brief:

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

## Verify

Inspect each repro, then independently rerun its command in the assigned disposable worktree per **principle-prove-it-works**. Check that the repro itself did not introduce the failure. Keep a finding when the output shows the failure and the failure breaks the intent. Drop the rest. Merge findings that share a root cause.

Adversaries probe different failure modes, so the verdict keeps every verified finding across all seats.

## Output

- **Intent**: the restatement.
- **Reviewers**: identify the independent seats (angles) that completed and any dropouts. If only the parent could run checks, label that coverage explicitly.
- **Findings**: for each verified finding, the command, its output, how it breaks the intent, and the adversaries that found it. Say “no verified findings” when reviewed evidence yielded none. If no reviewer or parent check ran, report incomplete coverage.
- **Dropped**: for each adversary, the count of dropped findings and why.
