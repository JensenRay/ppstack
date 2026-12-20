# Performance & Profiling

Tie every optimization to a measurement, never to guesswork from reading source. Vet every baseline and result with the `benchmark-checklist` skill.

## Measure & Diagnose

1. Capture a baseline on a realistic workload (or analyze the supplied `.cpuprofile`, heap snapshot, trace, or spindump; query large captures via script/SQLite instead of dumping raw data).
2. Map the hot path, retainer chain, or wait reason to exact source locations. Confirm the bottleneck before editing.

## Optimize (One-Shot or Hillclimb)

Apply the performance mantras in order, cheapest first:
1. Don't do it (drop unused work).
2. Don't do it again (cache/reuse).
3. Do it less.
4. Do it later.
5. Do it off the critical path.
6. Do it concurrently.
7. Do it cheaper.

- **One-shot fix:** implement the minimal fix, verify correctness, capture paired before/after numbers on the same workload, and stop once the target is met.
- **Iterative hillclimb:** freeze a repeatable benchmark + regression gate first. Change one hypothesis per iteration, measure, keep only wins past noise with green tests, revert everything else, and record each iteration (hypothesis, before, after, verdict) in the handoff until the stop target is met or ideas are exhausted.
