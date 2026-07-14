# Color, Contrast, and Accessibility

Accessibility is a design requirement, not a QA step to run at the end. Build it in at each decision point below; retrofitting it after visuals are locked is where it gets skipped or half-done.

## Contrast

- Body text and essential UI text against its background: at least 4.5:1 contrast ratio (WCAG AA).
- Large text (roughly 18pt+/24px+, or 14pt+/18.66px+ bold) and non-text UI elements that convey meaning (icons, focus outlines, form field borders): at least 3:1.
- Never rely on placeholder text as a substitute for a visible label — placeholder text disappears the moment the user types and typically has weaker contrast by design.

## Never rely on color alone

Any information conveyed by color (status, error state, category) needs a second channel — an icon, a text label, a pattern, or a position. A red vs. green status dot with no accompanying text fails for colorblind users and anyone in a hurry skimming in grayscale. "The invalid field is the one with a red border" needs to also say what's invalid in text near the field.

## Focus and keyboard

Every interactive element must have a visible focus indicator distinct from hover state — don't remove the browser default focus ring without providing an equivalent or better one. Tab order should follow visual/logical reading order. Test (or reason through) whether every action reachable by mouse is also reachable by keyboard alone: modals, custom dropdowns, drag interactions, and hover-revealed actions are the most common places this breaks.

## Touch targets

Interactive elements need a minimum touch target of roughly 44×44px (even if the visible icon/label is smaller — use padding to extend the hit area), with adequate spacing between adjacent targets to avoid mis-taps, especially in dense UI like table row actions.

## Motion and vestibular sensitivity

Respect `prefers-reduced-motion` — provide a reduced or static alternative for any animation that isn't purely decorative, especially large-scale parallax, zoom, or auto-playing motion. See `18-motion-and-animation.md`.

## Screen readers and semantics

Use semantic structure (headings in order, real buttons and links rather than styled `div`s, form labels programmatically associated with inputs) so assistive technology can navigate the page's structure, not just read words left to right. Give icon-only buttons an accessible name (e.g., "Delete project," not just an icon) even if no visible text label is shown. Live-updating content that isn't the result of a direct user action (a toast, an async validation result) should be announced via an appropriate live region rather than only appearing visually.

## Writing accessible copy

Error and instructional text should be specific enough to act on without relying on color or position ("Password must be at least 8 characters" beats a red border alone). Link text should make sense out of context — avoid "click here" repeated multiple times on one page, since screen reader users often navigate by jumping between links.

## When you can't verify directly

If you can't run an automated contrast checker or screen reader in the current environment, say so explicitly and state your reasoning for the choices made (e.g., "this gray on white is close to the 4.5:1 threshold — verify with a contrast tool before shipping") rather than asserting compliance you haven't checked.
