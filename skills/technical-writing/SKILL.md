---
name: technical-writing
description: Write clear, concise docs, RFCs, READMEs, PR descriptions, and commit messages free of AI writing slop. Use for /skill:technical-writing.
---

# Technical Writing

Write so a tired engineer understands on the first read.

## Structure (Pick One Mode)

- **Tutorial:** learning by doing; every step yields a visible result.
- **How-to:** direct commands to solve one concrete problem.
- **Reference:** dry, complete facts mirroring the real API/structure.
- **Explanation:** bounded design context, rationale, and tradeoffs (the only mode for opinion).

## Clarity & Style

- Use active voice, present tense, direct commands for procedures, and real file/symbol/flag names.
- One idea per sentence (~20–25 words max). Put conditions before instructions.
- Sentence-case headings, numbered lists for sequences, bullets for parallel items, code font for symbols.
- Keep PR bodies under 40 lines; link logs and tables instead of pasting dumps.
- Make every count, path, or command true at the current revision.

## Cut AI Slop

- No filler ("in order to", "it is important to note", "highlights...", "ensuring..."), no chatbot openers/closers, no decorative emojis.
- No AI buzzwords or abstract metaphors (`delve`, `crucial`, `leverage`, `utilize`, `landscape`, `pivotal`, `showcase`, `underscore`, `vibrant`, `substrate`, `paradigm`, `flywheel`, `north star`). Use plain words (`use`, `is`, `has`).
- No em dashes (`—`) or mid-sentence colons as connectors; use periods or commas.
- No forced rules of three, no "not just X, but Y", no vague attributions ("experts say"), no bold-label restatements.
- Say what it does with a concrete mechanism or number, not how it feels.
