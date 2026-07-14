# Visual Design and Typography for Product UI

This file covers visual decisions specific to *functional* product UI (dense screens, data tables, settings pages, forms) — where legibility and scannability outrank distinctiveness. For marketing pages, landing pages, and brand-forward surfaces where a bold aesthetic point of view is the goal, use the `frontend-design` skill instead; the two have different priorities and shouldn't be conflated.

## Type is a hierarchy tool first, a personality tool second

In product UI, type scale exists to let someone scan a screen and immediately know what's a page title, a section header, a label, and a value — before reading a single word. Keep the scale small and consistent (typically 4–6 sizes total across an entire product) rather than introducing a new size per screen. A screen with inconsistent heading sizes reads as unfinished even if every individual choice looks fine in isolation.

## Density is a decision, not an accident

More information visible at once trades off against scannability and touch-target size. Decide deliberately:
- **High density** (data tables, admin tools, trading/monitoring dashboards): tight line-height, smaller type, minimal padding — appropriate when the user is a repeat expert who values seeing more at once over generous spacing.
- **Low density** (onboarding, marketing, first-run empty states): generous whitespace, larger type — appropriate when the user is new and needs the interface to feel calm and unambiguous.
Don't apply one density rule to an entire product uniformly if it has both a novice-facing marketing surface and an expert-facing power-user surface — they can and often should differ.

## Consistency of components over novelty

Reuse existing spacing units, corner radii, shadows, and component variants from whatever design system already exists rather than introducing a one-off. A new button style for a single feature reads as a bug to most users ("why does this button look different?"), not as intentional variety. Novelty is a `frontend-design` concern for brand surfaces; product UI earns trust through predictability.

## Icons

Never rely on an icon alone to convey meaning unless it's truly universal (a trash can, an X to close) — pair with a text label, or at minimum an accessible name and a tooltip, especially for actions with consequences (archive vs. delete use visually similar icons in many icon sets; don't let that ambiguity ship). Keep icon style (stroke weight, fill vs. outline, corner treatment) consistent across a single screen.

## Data visualization inside product UI

When a screen includes charts, sparklines, or stat tiles, treat that as its own discipline — consult the `dataviz` skill for chart form, color mapping, and layout rather than improvising.
