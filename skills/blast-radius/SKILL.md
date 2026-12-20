---
name: blast-radius
description: Find what a change could break outside its diff and prove the key safety fact with real code. Use for /skill:blast-radius or checking downstream impact.
---

# Blast Radius

Find breakage beyond the diff — what simple symbol grep misses.

1. **Read the full change:** added, modified, and removed symbols plus implicit behavioral changes.
2. **Find the load-bearing safety fact:** identify the one or two facts that make the change safe (or unsafe) and focus there instead of listing vague maybes.
3. **Trace past grep:** inspect pinned dependency source, execution order (microtasks, lifecycle hooks, teardown), serialization/wire formats, DB schemas, feature flags, and indirect callers.
4. **Prove it by running code:** climb as high as cheap — (1) claim, (2) exact `file:line`, (3) step-by-step unreachability, (4) script/test executing the real code, (5) live app repro — and state where proof stopped.
5. **Report:** What changed, the load-bearing safety fact + proof level, confirmed **Risks** (`file:line`, likelihood, impact, repro), **Cleared** checks, and the cheapest pre-merge guard.
