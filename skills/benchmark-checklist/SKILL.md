---
name: benchmark-checklist
description: Audit a performance measurement (limiter, tuning, physical limits, errors, repeatability, end-to-end relevance, and work verification) before reporting or acting on it. Use for /skill:benchmark-checklist.
---

# Benchmark Checklist

Answer each question with evidence from a real run before trusting or shipping a performance claim. For a quick ballpark, check at least questions 4 and 7 and label it as a single run.

## Before Running

- State the exact claim ("export is 30% faster at p50 on 60k rows").
- Inspect the measurement script to know what it times, counts, and skips.
- Check host load (`uptime`, `nproc`); if noisy, interleave A/B runs and note it.

## Seven Checks

1. **Why not double? (Limiter):** profile in a separate run (`top`, `node --cpu-prof`, `py-spy`, `perf`, `strace -c`) and map the bottleneck to source. Verify the load generator did not saturate first.
2. **Was it tuned?** Run both sides with production builds, flags, pools, indexes, and matching cache warmth so you compare implementations, not defaults.
3. **Did it break physical limits?** Sanity-check throughput against CPU cores, disk/network bandwidth, and Amdahl's law. Numbers past physical limits usually measure a cache hit, no-op, or bug.
4. **Did it error?** Count failures and verify output correctness — errors are often fast.
5. **Does it reproduce?** Run at least 5 alternating trials (A, B, A, B...) and report median and range. Gaps smaller than run-to-run spread are inconclusive.
6. **Does it matter end to end?** Pair micro-benchmarks with the user-facing path at realistic scale.
7. **Did the work happen?** Confirm requests reached the target, data was materialized/written (not skipped by laziness or JIT dead-code elimination), and results were consumed.

## Report

Lead with verdict (`faster`, `slower`, `no measurable difference`, or `inconclusive`), metric + unit, run count, median + range, and the measured limiter. Call it `inconclusive` whenever the limiter is unknown, one side was untuned, or checks 4 and 7 were missed.
