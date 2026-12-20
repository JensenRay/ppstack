---
name: tdd
description: Write a focused failing regression test before fixing a bug when a cheap local test path exists. Use for /skill:tdd or test-first bug fixes.
---

# TDD Bug Fix

Use when a bug has a clear, cheap local test path; skip adding a brittle or heavy test if mocking or infrastructure setup would dominate, and use the closest executable regression check instead.

1. **Understand the bug:** intended behavior, actual behavior, affected path, smallest reproduction.
2. **Pick the narrowest test layer:** prefer an existing unit, component, or focused integration suite.
3. **Write the failing test first:** assert observable user/caller behavior, not internal implementation details.
4. **Run before fixing:** confirm it fails for the exact bug, not setup error.
5. **Apply the minimal fix:** satisfy intended behavior without weakening existing assertions or widening scope.
6. **Rerun:** confirm the new regression test and nearby checks pass, and record failing-before and passing-after output.
