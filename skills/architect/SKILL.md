---
name: architect
description: Design types, signatures, state ownership, and module boundaries before implementing non-trivial changes. Use for /skill:architect or design work crossing function boundaries.
---

# Architect

Trace every subsystem the change touches before writing logic, then settle **one** coherent design:

- Core types, data shapes, and public signatures (model state with state machines, discriminated unions, or tables rather than scattered flags).
- Module boundaries where each piece of state has one owner, each operation has one path, and callers need to know as little as possible.
- Tradeoffs, migration risks, and how callers will be updated in one wave.

If an assumption depends on uncertain runtime behavior, test it with a minimal throwaway probe before finalizing. Redesign rather than stacking workarounds. Leave production code untouched if only design was requested.
