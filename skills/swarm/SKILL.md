---
name: swarm
description: Partition independent work across parallel pp-worker runs, verify each with pp-reviewer, and dispatch a new pp-worker to integrate when one combined delivery is needed. Use for /skill:swarm.
disable-model-invocation: true
---

# Swarm

**Master only.** Divide genuinely independent work across slices. Never duplicate the same brief for competing attempts.

## Rules

1. Give each slice a distinct scope, question, or disjoint file set. Keep coupled work in a single `pp-worker`.
2. Isolate concurrent writers with `worktree: true` (on a clean git tree) or distinct persistent `cwd` directories.
3. Every slice is verified by its own fresh `pp-reviewer`. Only `verdict: "pass"` counts.
4. If the slices must produce **one combined delivery** (merged code or a combined report), wait for all slices to `pass`, then dispatch a **new** `pp-worker` (D) to integrate them and a fresh `pp-reviewer` to verify D. Never combine outputs in the Master chat.
5. If the user explicitly wants separate deliverables, skip integration and relay each reviewer's verdict and handoff path.

## Native Workflow (`workflow: true`, `async: true`)

```js workflow
const slices = [
  { key: "a", task: "Slice A scope, brief, and checks..." },
  { key: "b", task: "Slice B scope, brief, and checks..." },
  { key: "c", task: "Slice C scope, brief, and checks..." }
];

// Add worktree: true (or distinct cwd) when slices write files.
const works = await runs.all(slices.map((s) => ({
  key: `work-${s.key}`, agent: "pp-worker", task: s.task
})));
if (works.some((w) => !w.ok)) {
  return {
    status: "failed",
    stage: "work",
    slices: slices.map((s, i) => ({ key: s.key, ok: works[i].ok, error: works[i].error, handoff: works[i].outputReference }))
  };
}

const reviews = await runs.all(works.map((w, i) => ({
  key: `review-${slices[i].key}`, agent: "pp-reviewer",
  task: `Verify slice ${slices[i].key} against its requirements.\nHandoff: ${w.outputReference}\nArtifacts: ${JSON.stringify(w.artifactPaths)}`
})));

if (reviews.some((r) => !r.ok || r.structuredOutput?.verdict !== "pass")) {
  return {
    status: "incomplete",
    slices: slices.map((s, i) => ({
      key: s.key, handoff: works[i].outputReference, review: reviews[i].structuredOutput ?? reviews[i].output
    }))
  };
}

// Omit below only when the user explicitly asked for separate deliverables.
const merged = await runs.run("integrate", {
  agent: "pp-worker",
  task: `Combine the accepted outputs into one coherent delivery and verify end to end.\nInputs:\n${works.map((w, i) => `- ${slices[i].key}: ${w.outputReference} (${JSON.stringify(w.artifactPaths)})`).join("\n")}`
});
if (!merged.ok) return { status: "failed", stage: "integrate", error: merged.error };

const finalReview = await runs.run("review-integrate", {
  agent: "pp-reviewer",
  task: `Verify the integrated delivery against the original goal.\nHandoff: ${merged.outputReference}`
});
return { handoff: merged.outputReference, review: finalReview.structuredOutput ?? finalReview.output };
```
