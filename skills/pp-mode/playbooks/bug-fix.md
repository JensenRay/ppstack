# Bug Fix

Every changed line must trace to runtime evidence. Never ship speculative defensive guards.

1. Reproduce the bug on the real surface first. If reproduction is blocked by missing access, stop and report the exact gap to the Master.
2. Binary-search the root cause: form hypotheses, instrument or inspect runtime state, and rule out causes until one mechanism is proven. Check git history when regression context helps.
3. Use `architect` if the fix crosses a function boundary. Follow `tdd` when a cheap local regression test is practical (verify test fails before fix, passes after).
4. Apply the smallest root-cause fix within scope, then rerun the original reproduction and confirm it passes.
5. Record failing-before and passing-after outputs verbatim in the handoff. Commit or open a PR only if authorized.
