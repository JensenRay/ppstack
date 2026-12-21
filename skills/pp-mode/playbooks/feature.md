# Feature

1. Trace the affected subsystem. Use the `architect` skill to settle one coherent data shape, types, and module boundaries before writing logic.
2. Keep coupled changes with one owner. If genuinely independent slices exist, note them in your report instead of spawning children yourself.
3. Implement in small verifiable units within scope. Migrate all callers of changed shared primitives. Use `typescript-best-practices` for `.ts`/`.tsx`, `frontend-design` for UI, and `deslop` before finishing.
4. Verify user-visible behavior on the real surface and record exact commands and observed outputs in your report. Flag anything inconclusive.
5. Open a PR per `pr.md` only if explicitly authorized.
