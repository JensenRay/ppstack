---
name: interrogate
description: Adversarially challenge a diff or design to find concrete bugs, regressions, or broken assumptions without applying fixes. Use for /skill:interrogate or stress-testing a change.
---

# Interrogate

Try to break the change or design. Report only concrete, proven findings. Do not apply fixes.

1. Restate the intended behavior from the request, commits, or spec.
2. Inspect the actual diff, affected callers, edge cases, failure paths, and assumptions.
3. For each potential defect, verify trigger, reachability, and mismatch against intent:
   - If you have execution tools (`pp-worker`), prove each finding with a failing test, repro command, or real probe output.
   - If you are read-only (`pp-reviewer`), cite exact `file:line` source proof, contract contradictions, or recorded test output; if runtime verification is required and unavailable, mark the check `blocked`.
4. Drop unproven speculation, style nitpicks, and hypotheticals that require unrelated future changes. Merge findings sharing a root cause.
5. Report: **Intent**, **Confirmed Findings** (location, expected vs observed, evidence), and **Coverage Gaps** (or `No confirmed findings`).
