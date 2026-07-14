# Responsive and Mobile Adaptation

Responsive design is not "the same layout, scaled down." Decide explicitly, per breakpoint, what changes structurally — what collapses, what reorders, what disappears, and what stays.

## Design mobile as its own decision, not a fallback

For any layout with more than one column or more than a few interactive elements, explicitly design (or at least describe) the narrow-viewport version rather than assuming it will "just reflow." Ask what the single most important action or piece of information is on this screen — that's what should remain immediately visible and reachable on a small screen, even if everything else has to collapse, paginate, or move behind a tap.

## Content priority over uniform shrinking

When space is constrained, decide what's cut or deferred rather than shrinking everything proportionally until it's illegible. A data table with eight columns on desktop might show three on mobile with the rest available via a row expansion or detail view — decide which three based on what the user actually needs at a glance, not just the first three in source order.

## Touch vs. pointer

Hover-dependent interactions (hover-to-reveal actions, tooltips as the only way to see supplementary info, hover states as the only affordance signal) have no equivalent on touch devices. Any interaction essential to the task needs a touch-compatible path — a visible always-on affordance, a tap-to-reveal, or a long-press with a discoverable alternative.

## Input adaptation

Use native form controls appropriate to touch (larger tap targets, native date/select pickers where they're better than custom ones on mobile) and make sure the on-screen keyboard doesn't obscure the field being edited or the submit action.

## Orientation and viewport variance

Don't assume a single fixed viewport. Reason about at minimum: a small phone in portrait, a tablet, and a resized desktop browser window — a design that only works at exactly 375px or exactly 1440px will visibly break for a meaningful share of real users.

## Performance as a UX concern

On a slow connection, what appears first matters as much as what the final state looks like. Prioritize the layout and critical content appearing before secondary content and images — a screen that's blank until everything loads reads as broken far more than one that progressively fills in.
