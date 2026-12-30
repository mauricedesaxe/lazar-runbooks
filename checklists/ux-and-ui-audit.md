# UX and UI audit

Functional QA asks "does it work?" A UX and UI audit asks "does it read cleanly, fit how a person thinks, and make the next action obvious?" Run both against a real running build (preview deployment first, local fallback) and judge real screenshots, never component source code alone.

Primary sources: *Refactoring UI* by Adam Wathan and Steve Schoger, and [*Laws of UX*](https://lawsofux.com) by Jon Yablonski.

## Visual design (Refactoring UI)

- **Hierarchy is a budget.** Spend size, weight, and contrast on the few elements that matter most. Most of a screen stays quiet. Flag views where everything competes for attention or the primary action does not read as primary.
- **Space does the grouping.** Put related controls close together and unrelated groups further apart. Proximity communicates structure faster than extra borders or headings. Flag cramped groups, orphaned labels, and erratic section spacing.
- **One accent, many grays.** Use one primary accent hue and lean on neutrals for the rest. Prefer subtle backgrounds and borders over saturated color. Flag low-contrast text, decorative color, and palette drift across views.
- **Depth signals interaction.** Elevation, borders, or deliberate visual cues should mark interactive controls. Flag flat elements that are clickable without affordance, and raised elements that are static.
- **Type stays readable.** Body copy needs comfortable size, contrast, and line height, with reasonable line lengths (45 to 75 characters for prose).
- **One primary action per view.** Distinguish primary, secondary, and destructive actions by more than color alone. Flag competing primary buttons or secondary actions styled as primary.

A deliberate visual style (dense data tables, terminal-inspired tools, neo-brutalism) is not a finding by itself. Check that it still honors hierarchy, grouping, readability, and clear actions.

## Cognitive fit (Laws of UX)

- **Hick's Law.** Decision time grows with the number of choices. Flag screens that force too many options at once, especially under load.
- **Fitts's Law.** Target acquisition depends on size and distance. Flag primary buttons that are too small or placed far from the user's current focus.
- **Jakob's Law.** Users expect controls to behave like standard web and OS conventions. Flag custom dropdowns, toggles, or links that break native behavior without a clear reason.
- **Miller's Law.** Working memory is small. Chunk long ungrouped lists, tables, and multi-field forms into scannable groups.
- **Serial position.** People notice the first and last items in a sequence most. Do not bury key actions in the middle of a list or place destructive actions where users skim past them.
- **Von Restorff effect.** Distinct items draw attention. Make the critical status or action visually distinct, and avoid highlighting decorative elements.
- **Doherty threshold.** Direct interactions should respond under ~400 ms to keep users in flow. Flag slow actions that lack immediate optimistic feedback or an honest progress state.
- **Aesthetic-usability effect.** Visual polish raises user trust and tolerance for real complexity. Fix alignment, wrapping, and spacing defects that make working software feel broken.

## Decision clarity checks

Whenever a screen presents choices, statuses, or error recovery, compare two plausible situations that require different user actions:

1. Can the user tell the two states apart at a glance without reading dense fine print?
2. Are the two zeros distinct? "Genuinely empty" and "failed to load" must never look identical.
3. Does every error state tell the user what failed and the exact next action to recover?
4. Do destructive actions clearly state their blast radius and require proportional confirmation?

## Accessibility floor

Accessibility is a hard floor, not an optional heuristic:

- Every primary flow works completely by keyboard with visible focus indicators and logical tab order.
- Every input, icon button, and dialog has an accessible name and label.
- Text and interactive controls meet WCAG AA contrast ratios.
- Primary flows hold up on a phone viewport (390x844) without horizontal clipping or buried actions.

## Audit procedure

1. Exercise the happy path, every reachable state (default, loading, empty, error), every user role, and a 390x844 mobile viewport in a real browser.
2. Compare before and after screenshots at identical viewport size, theme, and scroll position when editing an existing view. Check whether a new metric or banner crowds out the screen's primary task.
3. Record each finding with the exact screen, the violated principle, a screenshot, and the concrete change to make. "Looks off" is not a finding.
