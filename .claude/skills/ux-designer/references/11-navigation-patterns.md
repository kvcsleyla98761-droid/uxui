# Navigation Patterns

Navigation's job is to let a person always know where they are, where they can go, and how to get back — across every device and screen size, not just the primary desktop layout.

## Picking a nav pattern

- **Top nav / horizontal tabs**: few top-level sections (roughly ≤6–7), all equally important, users move between them often.
- **Sidebar**: more sections, or sections with their own sub-navigation, common in dense admin/product tools where the user stays in one area for a while.
- **Bottom nav (mobile)**: 3–5 primary destinations for a mobile-first or mobile-heavy product, reachable with a thumb.
- **Breadcrumbs**: deep hierarchical structures where a user needs to see and jump between ancestor levels, not just go back one step.
- **Tabs within a page**: switching between views of the *same* object (a project's Overview/Files/Settings), not for unrelated top-level destinations — don't use page-level tabs as a substitute for real navigation, since they don't produce shareable URLs or appear in navigation history the way a full navigation transition would.

## Always show current location

Whatever pattern is chosen, the current section must be visually distinct from the others (not just on hover) — a nav that only highlights on hover gives no persistent answer to "where am I."

## Back behavior

"Back" should return to the state the user actually came from, including scroll position and applied filters, not reset to a default view. If a flow is a multi-step process rather than free navigation, prefer an explicit in-flow back (a "Previous" button that keeps entered data) over relying on the browser back button, which is more likely to lose state.

## Search as navigation

For products with more content or destinations than fit in visible navigation, provide search as a parallel wayfinding path, not a replacement for structure — users who already know the IA should still be able to navigate without typing, and users who don't should be able to search their way to the right place.

## Mobile adaptation

Don't just shrink desktop nav — decide explicitly what collapses into a hamburger/overflow menu versus what stays persistently visible. The 1–2 most frequent actions for a mobile user of this product should remain one tap away, not buried in a menu just because desktop had room to show everything.

## Deep links and shareability

Any content reachable via navigation should also be reachable via a direct URL/link when the platform supports it, and arriving via that direct link should still show the user their place in the surrounding structure (not drop them into an orphaned view with no way to see what else exists).
