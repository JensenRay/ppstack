# Refactor

Structure changes; external behavior does not. Do not sneak in new features or unrelated bug fixes.

1. Pin current behavior first with a characterization test, snapshot, or equivalence script (typecheck and lint alone are not a pin).
2. Design the target shape (use `architect` across function boundaries). Every restructure must reduce reader load, branching, or invalid states.
3. Subtract before adding: remove dead code, collapse one-caller wrappers, and drop redundant checks first.
4. Move in small behavior-preserving steps, keeping the pin green. Migrate all callers and delete legacy APIs in one wave with no compatibility shims. Spot-check string and doc references.
5. Prove equivalence on the real artifact and revert any change that does not simplify the code. Record the pin and equivalence output in your report.
