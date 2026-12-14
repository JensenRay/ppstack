# Continuous UI motion

Trace the real interaction from **trigger → destination → return position**. Identify the object the user follows. Check the current animation mechanism, timing, curves or springs, input methods, and reduced-motion behavior. Keep the object recognizable in both directions.

For a motion audit, rank up to 10 abrupt transitions. Prioritize frequent, disorienting jumps that cost little to fix. For each, give the platform, trigger, current jump, pattern, shared elements, proposed timing and curve, benefit, affected files, and risk. Stop at recommendations for a review. For an authorized implementation, work on one transition at a time. Skip the ranking when the user names the transition.

## Transition patterns

| Pattern | Motion path |
|---|---|
| a · Page navigation | Carry the row title and thumbnail into the detail title and header image. The previous title can shrink into the back control. Tuck the large title into the top bar on scroll. Retrace the path on return. |
| b · Card expansion | Expand the card frame, cover, and corners into the detail view. Scale the same title and bring in the body later. Close or pull down to the original card, not the screen center. |
| c · Mini bar expansion | Expand the player bar or upload pill into an opaque panel. Move the cover, title, and primary button with it. On a full-screen phone player, the background can scale to 0.94 and darken by 30%. Never scale the whole desktop window. |
| d · Search and filtering | Move the search field into the top bar as the title leaves and Cancel enters. Move matches from their old positions and fade out nonmatches. Use the same approach for a desktop command palette. |
| e · Summary to chart | Turn a sparkline, bar, or progress ring into the corresponding chart mark. Move the label into the title and scale the number with it. Keep the mark visible throughout. |
| f · Control opens a panel | Unfold a menu or date picker from the corner nearest its trigger. Stagger items by about 25ms as the panel finishes opening. Let the highlight follow the pointer. Move neighbors aside on insertion. |
| g · Tab switching | Move one shared selection indicator. Move the leading edge first and let the trailing edge catch up. The indicator can lose 15% of its height at full stretch. Make room for labels and bring content in from the selected side. |
| h · Layout reflow | Keep IDs stable across insertion, removal, sorting, and grid/list switches. Move each item between its own positions. When an item wraps, exit at the row end and enter at the next row start rather than crossing other items. |

## Rendering and timing

- **Preserve identity.** Reuse one node or pair the endpoints with a unique shared ID. Measure both rectangles and commit the final layout once. Animate translation and scale with `transform`, not per-frame `width`, `height`, `top`, or `margin` changes. Scale text instead of crossfading copies.
- **Stage the content.** Finish fading out departing content by 25%–35% of the transition. Begin fading in new content at 45%–55%. Keep expanding panels opaque. Raise the moving object above its neighbors, then restore its stacking order. Interpolate corner radii and keep inner and outer contours evenly spaced.
- **Match the platform.** For expansion and collapse, use the project's spring or `cubic-bezier(.32, .72, 0, 1)`. On phones, start at 450–700ms for full-screen expansion, 350–500ms for menus and drawers, and 400–450ms for selection indicators. Start desktop timings at two thirds of those values. Shorten them for keyboard input. Use `ease-in-out` within a screen and stagger list items by 20–50ms.
- **Allow interruption.** Track drags 1:1. A dragged card can shrink to 0.82. On release, carry its velocity toward the nearer endpoint. Let repeated or reversed input take over from the current frame. Never queue input behind an animation.

## Platform implementation

- **Web navigation.** Check target browsers. For same-document navigation, start `document.startViewTransition` in the router's navigation hook. Commit the DOM update inside its callback before the final snapshot. Match each pair with a `view-transition-name` unique within each snapshot. For same-origin cross-document navigation, both documents opt in with `@view-transition { navigation: auto; }`. Navigate normally when unsupported.
- **Web reflow.** Use FLIP. Measure the old rectangle (**First**), apply the final layout and measure again (**Last**), transform back to the old bounds (**Invert**), then animate to identity (**Play**). Reuse Motion's `layout` or `layoutId`, Svelte's `animate:flip`, or Vue's `TransitionGroup` where available. Do not add a library for one transition.
- **Phone and desktop.** On phones, drive taps, swipe-back, and pull-down dismissal from the same transition progress. Respect safe areas. On desktop, limit motion to the affected pane, sidebar, or dialog. Keep hit targets stable. Do not animate window resizing or responsive breakpoint changes. For Electron and Tauri, test the web implementation and fallback in the actual WebView.
- **Native apps.** Check platform versions. In SwiftUI, use `matchedGeometryEffect` within a view. For iOS 18+ navigation, pair `matchedTransitionSource` with `.navigationTransition(.zoom(...))`. In Android Compose, use `SharedTransitionLayout` with `sharedElement` or `sharedBounds` and integrate Predictive Back. In Flutter, use `Hero` across routes and `AnimatedList` for insertion and removal.

## Acceptance checks

- [ ] Compare the first and last frames with their resting screens. Check position, size, and content. Slow playback or drag slowly to spot one-pixel jumps, ghosting, or content showing through.
- [ ] Try long and short titles, missing images, empty and scrolled lists, and first and last items. Return to the correct item and scroll position.
- [ ] Click rapidly, reverse halfway, and cancel a drag. Check for immediate response, stuck overlays, and locked input.
- [ ] Enable `prefers-reduced-motion: reduce` or its platform equivalent. Remove travel, scaling, and stagger. Switch immediately or fade for about 150ms. Test both directions.
- [ ] Move focus to the panel title or first control on open and back to the trigger on close. Test keyboard access and check for missed or repeated screen reader announcements.
- [ ] Check supported phone and desktop layouts in light and dark themes. Confirm the action still works with animations disabled or the API unavailable. Run relevant tests and report any unverified cases.
