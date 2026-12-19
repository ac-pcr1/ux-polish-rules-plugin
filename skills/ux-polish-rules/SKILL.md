---
name: ux-polish-rules
description: Apply tiered UX feel-and-polish rules when building or reviewing app and web UI: feedback, states, errors, forms, accessibility, motion timing, and optional premium styling.
---

# UX polish rules

Use this when building a new screen or component, or reviewing an existing one. The rules come in three tiers. Apply them differently.

- **Tier 1, hard rules.** Always apply. They rest on perception, accessibility standards, or not harming the user.
- **Tier 2, defaults.** Apply the principle always. The number is a starting point: define it once as a token and tune it per product and platform.
- **Tier 3, style.** Fashion-dependent. Apply only when the user asks for a premium, polished, or "expensive" look, or the brand already uses it.

When reviewing, report findings grouped by tier, with the fix. When a Tier 2 value is changed, say why. Never present a statistic as proof. Use the laws in section 4 as review lenses, not citations.

## 1. Tier 1: hard rules

### Feedback and waiting
1. Every action answers within 100 ms (pressed, busy, or done). Then lock the control so it can't be double-submitted.
2. Anything slower than 400 ms shows real progress: percent, step, or time left. A bare spinner is not progress.
3. Every wait has an ending: time out, say what broke, offer a retry.
4. Loading, empty, and error are three different screens. Never reuse one for another.
5. Use skeletons shaped like the content for layout-shaped loads.
6. Reserve space for late content so nothing shifts under the user's finger.
7. Predictable actions update optimistically and revert visibly on failure.
8. A pending item is never shown as final.

### Errors and input
9. A failed request never destroys what the user typed.
10. Errors say what to do next, sit next to the field that caused them, and are scoped to the failing widget, not the whole page.
11. Offer an inline retry of only the call that failed. Offline means queue the action and resume, not crash.
12. Validate on blur, not only on submit. Confirm correct fields. Show rules while typing and tick them off.
13. Design every field state: default, focus, filled, error, success, disabled.
14. Destructive actions name the object and count, prefer undo over a confirm dialog, and sit away from the safe action. Check for unsaved work before discarding a draft.

### Navigation and state
15. Put view state in the URL: page, sort, filters, selected tab. Refresh, back, and share must keep it. Back restores scroll position.
16. Show totals and position ("26–50 of 1,284", "step 2 of 4", "End of results").
17. No dead ends. Zero results, empty states, and errors always offer a next step.
18. Every modal has an X, Esc, and a working backdrop click. Move focus in, trap it, return it on close. Never stack modals. On a phone, use a bottom sheet.
19. Use real semantic elements (button, a, label, input). Never a clickable div.

### Accessibility
20. Text contrast at least 4.5:1. UI edges, icons, and focus rings at least 3:1.
21. Visible focus: use :focus-visible, 2 px. Never remove the outline without a replacement.
22. Touch targets at least 44 x 44 px, grown with padding, not by enlarging the icon.
23. Name every icon-only control. A placeholder is a hint, never the label.
24. The layout reflows at 200% zoom. Honour reduced motion with a fade, never a flight.
25. Tables: sticky header, visible sort state (and aria-sort), right-aligned tabular numbers, stack rows on narrow screens.

### Hierarchy and honesty
26. One primary action per view. One loud element per card.
27. Button labels are a verb plus an object ("Delete 3 files", not "OK").
28. Search never ends on "no results": correct, broaden, or offer an exit. Debounce and abort stale requests. Support arrow keys, Enter, and Esc.
29. Menus past about 10 items get type-to-filter. Fewer than 5 options use a segmented control or radios.
30. Onboarding asks permissions at the moment of need, lets people try before a signup wall, and gives every step an exit.
31. No dark patterns: drip pricing, fake urgency or social proof, pre-ticked extras, confirmshaming, hard-to-cancel flows, disguised ads, fake close buttons, endless nagging.
32. Motion: animate transform and opacity only. Entrances ease out. Motion is interruptible and grows from its trigger. Bounce is for celebrations, not frequent controls.

## 2. Tier 2: defaults (define as tokens, then tune)

Declare these once in the theme or token file. Do not scatter literals. Adjust for platform (iOS, Material, web) and density, and note any deviation.

| Token | Default | Rule it serves |
|---|---|---|
| duration-feedback | 100 ms | press feedback starts immediately |
| duration-ui | 150–250 ms (200) | normal transitions |
| duration-complete | 300 ms | finishes an action |
| duration-large | 350 ms | card expand, large moves |
| stagger | 70 ms | list rows, digits, emoji |
| easing-default | ease-out | entrances and responses |
| press-scale | 0.95 | button press sinks then springs back |
| drag-lift-scale | 1.05 | drag to reorder |
| spring-damping | 0.8 (about 1.5% overshoot) | only where a spring is warranted |
| touch-target | 44 px (48 for primary button height) | reachable controls |
| field-height | 56 px | form fields |
| space-field-gap / space-before-cta | 16 / 32 px | form rhythm |
| space-grid | 8 pt (24 around, 16 between groups, 8 between lines) | consistent spacing |
| text-tiers | 3 text tiers, 1 accent for the action | colour discipline |
| radius-inner | outer radius minus padding | concentric corners |
| icon-stroke | match text weight | consistent icons |
| search-debounce | 200 ms | search |
| search-typo-slack | 2 edits | fuzzy matching |
| progress-start | never 0 (start about 20–30%) | goal gradient |
| dark-bg | deep grey, never pure black | dark mode |
| dark-text | white at about 87% | dark mode |
| dark-image-dim | about 82% brightness | dark mode |

Other Tier 2 principles: light comes from above and shadows fall down; raised surfaces are lighter in dark mode; show time left as a range or relative date for recent items; group results by what they do and highlight matched letters; put the express or fastest path first in checkout and put the total on the final button; offer a guest path and offer the account after payment; reserve the loudest element for what the user came for (make that number or title much larger).

## 3. Tier 3: style (only on request)

Use for "make it feel premium" or when the brand already has this look.

- Card base as a 3-stop gradient (dark into darker); thin pattern at about 8% opacity; content on one left edge; 1 px rim light at about 28% white; moving glare tied to tilt; one tight and one soft shadow.
- Frosted glass for bars (about 30 px blur), blur rather than block.
- Optical centring by eye (for example, nudge a play icon right), tight tracking on large type.
- Morphing instead of popping (alerts grow from the pill or origin).
- Glow instead of shadow on dark backgrounds, tonal elevation.
- Spring overshoot and rich micro-interactions (check draws, icon morphs, rolling numbers, reaction pops).

## 4. Review lenses (heuristics, not proofs)

Fitts (make the main action big and close), Hick (fewer visible choices), Doherty (respond within 400 ms), Jakob (follow conventions), proximity (label near its field), Von Restorff (one standout), goal gradient (never start progress at zero), Postel (accept messy input, clean it up), Tesler (let the system carry the work), peak-end (design the last screen on purpose), closure (let the next card peek). Some of these are weakly supported when stated as numbers (choice overload especially), so use them to ask a question about a screen, not to justify a decision.

## 5. How to apply

Building:
1. Put the Tier 2 tokens in the project's theme file first.
2. Implement all of Tier 1 for the component you are touching, including loading, empty, error, and offline states.
3. Apply Tier 3 only when asked.

Reviewing:
1. Check Tier 1 first and list violations by severity.
2. Flag Tier 2 values that are missing or scattered as literals, and ask whether to tokenise them.
3. Mention Tier 3 only as optional upgrades.

Attribution: distilled from 52 captions of the @motion_ui_interface posts. The numbers are the author's demonstration values, which is why they sit in Tier 2.