### Session pickup

**You own the resume point. Read the prior trail, don't redo it.**

1. Locate the prior trail per [Host runtime adapter](../references/runtime.md):
   - **On Pi:** run `uv run --no-project <skill-dir>/scripts/sessions.py --cwd <worktree>`. Each JSONL row gives a top-level Pi session's ID, path, worktree and update time (pass `--session-dir` if Pi started with one). Add `--id <session-id> --branch` for a listed session, or `--current --branch` for the active conversation. For a `pi-subagents` run ID, call `subagent_status({ id: "<run-id>", view: "transcript" })` (pass zero-based `index` for a multi-child run) and inspect the reported session file with `--cwd <child-worktree> --session-file <path> --branch`.
   - **On Antigravity:** use the built-in `conversations` skill to find the workspace conversation, or read `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` (checking `transcript_full.jsonl` only for lines with `truncated_fields`).
   - Start with the latest messages and compaction or branch summaries. Trace back to decisions that affect the remaining work. For a long transcript, give a worker the selected session and ask for a reduced timeline.
2. Reconstruct operational state. The branch and worktree, what already landed (`git log`, `git diff` against the base), the open todos, the decisions made. The prior trail is authoritative input. Resist the bias to re-derive it.
3. Diff done vs pending. Compare what shipped against what was planned, name the resume point, do not re-run the prior repro or redo completed work. A "let me verify from scratch" pass means you're treating the trail as untrustworthy when it's authoritative.
4. Route the remaining work to the matching playbook and pick the verdict: continue the execution, ship a finished recommendation, ratify or override a prior conclusion, or postmortem a failed run. The pickup playbook ends here. The routed playbook owns the rest.
5. Verify the inherited claims against the original goal on the real artifact (the **principle-prove-it-works** skill). A passing prior self-report is not the proof.

**Reply:** where the prior agent stopped, what you inherited vs redid (ideally nothing redone), the resume point, and the outcome.
