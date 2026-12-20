---
name: deslop
description: Clean AI-generated code slop, unnecessary comments, risky lint/type suppressions, and workaround code before commit. Use for /skill:deslop.
---

# Deslop

Inspect the scoped diff (default against `main`) and remove AI slop without changing intended behavior unless fixing a clear defect.

## Remove or Simplify

- **Unnecessary comments:** narration, section banners, commented-out code, and long justifications that restate code or apologize for workarounds.
  - **Keep only:** legal/license headers, public API doc comments, non-obvious external/platform constraints we cannot reshape, issue/RFC links, and `prettier-ignore` or style-only lint ignores.
- **Risky suppressions:** inspect every `@ts-ignore`, `@ts-expect-error`, `eslint-disable`, and `any` cast. If it hides a real type, correctness, or safety bug, fix the root cause instead of keeping the suppression.
- **Defensive noise & bloat:** redundant nil checks or `try/catch` blocks on trusted internal paths, single-caller pass-through wrappers, and deeply nested code that simplifies with early returns.
- **Internal surprises:** if code needs a warning comment (`IMPORTANT`, `do not remove`, `fine for now`), rename, extract, type, or fix the root cause (or encode the constraint in a type/test/lint) instead of polishing the comment.

Prefer minimal, focused edits in scope. Do not widen the fence. Report deletions, fixes, and any unresolved out-of-scope constraints concisely.
