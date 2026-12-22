---
name: no-comments
description: "Spawn Comment Sicko, fix accepted findings, and offer encodings for claimed constraints."
disable-model-invocation: true
---

# No comments

Spawn Comment Sicko. Act on accepted findings.

Defer to Comment Sicko's fresh perspective.

## Scope

Use the caller's files or diff. Otherwise use the current diff against the base branch, default `main`, including the working tree.

## Steps

1. Follow [Host runtime adapter](../pp-mode/references/runtime.md) to launch a fresh read-only reviewer (on Pi: `subagent({ agent: "reviewer", context: "fresh", ... })`; on Antigravity: `define_subagent(..., EnableWriteTools=False)` or `invoke_subagent(TypeName="research")`). In the task brief, instruct it to read `<mode>/worker.md` first, then read `<skills-dir>/no-comments/references/comment-sicko.md` in full and audit the scope (passing absolute paths to the target files or prepared patches). Do not restate its rules in the brief. If independent review is unavailable, stop and report it pending.
2. Inspect its report against the diff. Reject application-code edits, scope escapes, exception-protected deletions, misstated `MUST KILL` reasons, and flags that treat kept intentional code as guilty. Rerun one rejected report with the failure named. Reject a second, report it open, and fail `/skill:no-comments`. The reviewer is read-only. Apply accepted deletions yourself. Reshape flags on our-code surprises stay actionable. Audit missed scoped lint and TypeScript suppressions. Correctness or safety suppressions stay actionable `MUST KILL`s. Before accepting thin `IMPORTANT` or `do not remove` kills or keeps, trace their symbol or follow [why](../why/SKILL.md) on it. Keep or restore only with an exact exception and scoped proof. If a keep is refuted or still ambiguous, delete it.
3. Fix trivial accepted flags directly by deleting a dead path, dropping a parameter, or using the real API. If any fix needs a shape, read and follow [architect](../architect/SKILL.md) once for the accepted set and surrounding code. Stop at the sketch. Architect shapes. Step 4 implements.
4. Implement the smallest root-cause fix in scope. Remove every named workaround. If the root cause is out of scope, land the smallest in-scope fix and report the rest open. The **principle-fix-root-causes** and **principle-redesign-from-first-principles** skills guide intent only. Neither authorizes widening the fence nor fixing instances outside it. Never bolt on symptom guards.
5. Constraint comments say `do not remove`, `do not change wording`, or `talk to X before changing`. Leave keeps about things we cannot change. Offer the cheapest in-scope type, runtime, test, or CI lint. Wait for interactive approval. Unattended and eval require caller pre-approval. If approved, encode then delete. Otherwise delete, report the constraint open, and sketch out-of-scope work.
6. Report the deletion count, restored comments, reruns, architect sketch, fixes, encoding offers, encodings, unenforced constraints, and other open work.
