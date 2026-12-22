### Autonomous run

**You own the exit condition. Define done, then drive to it without stopping.**

1. State the exit condition as a checkable predicate before the first iteration (tests green, repro fixed, all N PRs merged, pixel-diff zero).
2. Use the host's native async completion notifications and status/scheduling tools per [Host runtime adapter](../references/runtime.md) (`subagent_status` on Pi; reactive wakeup and `schedule` on Antigravity) to track background workers. For a GitHub PR, run the watcher in [Babysit](babysit.md) with a bounded `--timeout` and read its verdict before the next check. Without an event source, choose the next check time from the expected runtime. Only promise monitoring for the lifetime the available tool supports.
3. Each iteration makes the smallest change the evidence justifies, verifies it against the predicate, commits if it advanced, discards changes that didn't help. Belt-and-suspenders that "might help" gets reverted, not left to ride.
   Sequence the work via the **sequence-verifiable-units** principle skill, verifying each unit before the next instead of batching checks at the end.
4. Mid-run discoveries that support the goal are yours. Repair in-scope failures, flaky verifiers and tooling that blocks the task. Record unrelated findings for the operator. Surface only irreversible actions, genuine product or preference calls no experiment can settle, or a real dead end. Keep the predicate as the main drive, and return to it after each side fix.
5. Checkpoint every iteration via the **show-me-your-work** skill, a row for what changed and whether the predicate moved.
6. Stop when the predicate is met. A plateau is not a stop, so keep going and pivot your approach to push past it. Surface a genuine dead end rather than spinning, and never relax the predicate to declare victory.

**Reply:** the exit condition, iterations run, what landed, what was discarded, final predicate state.
