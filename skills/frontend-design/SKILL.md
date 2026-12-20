---
name: frontend-design
description: Design, implement, or review frontend interfaces with clean layout, visual style, typography, interaction, motion, visual parity, and rendered verification. Use for /skill:frontend-design or UI work.
---

# Frontend Design

Choose user delight over implementation convenience. Inspect existing components, tokens, and design rules first; follow explicit user requirements, any visual parity baseline, and the project's design system before applying the defaults below.

## Layout & Visual Style

- Group related elements with alignment and whitespace. Avoid nested cards, oversized wrappers, and redundant dividers.
- Cut decorative slogans and filler subtitles; keep labels, units, errors, and accessible names.
- Reveal the primary action through placement, contrast, and weight.
- Minimalist neutral palette (~90% black/white/gray, ~10% single accent on primary actions or key data). Avoid gradients, neon, heavy saturation, and complex shadows.

| Element | Default (when project leaves open) |
| --- | --- |
| Type | Geist; headings 18px (600–700), body 14–16px (400–500). |
| Text color | `#181818` primary, `#6A6A6A` secondary on light backgrounds. |
| Spacing | Generous whitespace (~1.5× usual padding/margins), snapped to a 4px grid. |
| Corners | 8px–40px radii, tighter on small controls than large dialogs. |
| Icons | 18px with 1.5px stroke inside a 24px × 24px box. |

## Interaction & Motion

- Reveal secondary actions on hover, focus, or proximity without shifting layout. Provide touch targets and full keyboard access without hover timers.
- Give cascading desktop menus open/close delays and a safe-triangle path toward the submenu.
- For transitions, expansion, or layout reflow, follow [references/motion.md](references/motion.md). Keep subjects recognizable and interruptible.

## Visual Parity & Verification

- **Visual parity migrations:** capture baseline screenshots across states before editing; never modify baselines or harness rules to force a pass; verify zero unintended pixel diff against the baseline.
- **Verify the rendered UI:** inspect alignment, wrapping, narrow widths, long labels, keyboard/touch paths, and motion in the running app. CSS inspection alone is not proof; report what was exercised and what remains unverified.
