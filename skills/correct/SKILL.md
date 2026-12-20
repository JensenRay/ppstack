---
name: correct
description: Find recurring mistakes in a repository and prevent them structurally (architecture, types, lint, test, then docs last). Use for /skill:correct.
---

# Correct

Eliminate recurring agent or developer mistake classes so they cannot happen again.

1. **Cluster mistakes:** inspect recent commits, reverts, review comments, and workaround notes. A pattern counts as a class once it happens twice.
2. **Fix at the highest level that works:**
   - **Architecture:** give state one owner, provide one supported API, hide internals, delete dead legacy paths people copy.
   - **Types / Lint:** make invalid states fail compilation or a lint rule whose error names the replacement.
   - **Tests:** assert observable behavior; fix or delete tests that pass when behavior breaks.
   - **Docs (last resort):** only for genuine judgment calls nothing mechanical can enforce.
3. **Prove each guard:** demonstrate the new check fails on a real past mistake and passes after the fix.
4. **Prune rules:** pair any remaining prose rules with what enforces them, and delete rules once the mistake becomes impossible.
