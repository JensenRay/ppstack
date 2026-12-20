---
name: teach
description: Explain how a subsystem works and why it is built that way from real code and git/PR history. Use for /skill:teach or understanding unfamiliar code.
---

# Teach

Explain what a thing is, how it works, and why it is built that way in plain language. Do not modify project files.

1. **Ground in real sources:**
   - **How:** trace actual code paths, ownership, boundaries, and runtime flow (`file:line`).
   - **Why:** inspect git commits, PR discussions, and docs for original rationale and regressions. Cite authors' stated reasons and clearly label your own inferences or gaps in the record.
2. **Start plain and concrete:** define the thing in one or two clear sentences, then tie it directly to the codebase and walk through what actually happens at runtime. Skip listing every helper or repeating what the reader already knows.
3. **Build up visually when helpful:** for flows with 3+ moving parts, prefer a short progressive Mermaid diagram sequence (adding one part per step) over one giant all-at-once diagram.
4. **Stay direct:** plain sentences, no filler, no framing labels ("the key takeaway"), no quizzes or lecturing tone. Offer concrete next threads to explore if relevant.
