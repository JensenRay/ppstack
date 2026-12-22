---
name: frontend-design
description: "Design, implement, or review frontend interfaces. Apply layout, typography, color, icon, interaction, and motion standards. Verify the rendered result."
disable-model-invocation: true
---

# Frontend Design

Read and apply the [**experience-first** principle](../pp-mode/references/principles/principle-experience-first.md) first.

## Design context

Inspect the affected components, tokens, and design rules. Follow the user's explicit requirements first, then any required visual parity baseline, then the project's design system. Use the defaults below only for choices left open. Never edit a parity baseline to make a change pass.

For an interaction with no precedent, apply the [**exhaust-the-design-space** principle](../pp-mode/references/principles/principle-exhaust-the-design-space.md) before choosing a direction. When exploring different visual styles, vary the defaults rather than giving every prototype the same look.

For a review, report findings and recommendations without editing. For implementation, proceed within the authorized scope. Get approval before adding dependencies, changing the router, or expanding scope. If you delegate UI work, give the worker this file's absolute path.

## Layout and hierarchy

- Group related elements with alignment and whitespace. Avoid nested cards, oversized wrappers, and redundant dividers.
- Remove decorative slogans, subtitles, and explanations. Keep field labels, units, errors, and accessible names.
- Reveal the primary action through placement, contrast, and weight. Keep headings darker and heavier than body text.

## Visual style

Use the minimalist style of Apple's website. Keep 90% of the surface neutral (black, white, and gray). Reserve the other 10% for one accent color on primary actions or key data. Avoid gradients, neon, highly saturated colors, and complex card shadows.

## Typography, spacing, and icons

| Element | Default |
|---|---|
| Type | Use Geist throughout. Set headings at 18px, weight 600 or 700, and body text at 16px or 14px, weight 400 or 500. |
| Text color | Use `#181818` for primary text and `#6A6A6A` for secondary text on light backgrounds. |
| Spacing | Allow 1.5 times the usual padding and margins. Round all spacing to the 4px grid. |
| Corners | Use radii from 8px to 40px. Give small buttons tighter corners than large dialogs. |
| Icons | Use [Reicon](https://reicon.dev/docs) at 18px with a 1.5px stroke in a transparent 24px × 24px container. |

## Interaction

- Hide secondary actions until the user hovers, focuses within the region, scrolls near it, or interacts with it. Reserve space so targets stay still. Provide a tap target on touchscreens. Never make keyboard users wait for a hover timer.
- Give cascading desktop menus opening and closing delays. Form a safe triangle from the pointer's last position in the parent item to both ends of the submenu's facing edge. While the pointer travels through it toward the submenu, keep the submenu open and defer switching to siblings.

## Motion

For motion, including navigation, expansion, and layout reflow, read the [motion guide](references/motion.md). Keep the subject recognizable and let new input interrupt the transition.

For motion-only changes, preserve both resting layouts, content, actions, and routing. Do not add demo content or fonts. If the layouts also change, verify them before connecting them with motion.

## Verify the rendered result

Apply the [**prove-it-works** principle](../pp-mode/references/principles/principle-prove-it-works.md). Inspect the running interface for alignment, wrapping, whitespace, and occlusion. Try long labels at narrow widths. Traverse cascading menus diagonally, then try the keyboard and touch paths where supported. For motion, run the guide's acceptance checks.

Report what you exercised and what remains unverified. CSS values alone do not prove the result.

Sources: Zachary Zhang, [Frontend Rules That Get AI to Build Clean Interfaces](https://zacharyzhang.com/blog/ai-frontend-design-rules) and [Optimizing Animation in Desktop, Web and iOS Apps](https://zacharyzhang.com/blog/app-animation).
