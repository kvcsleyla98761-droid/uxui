# Example: Component Spec (Handoff-Ready)

Worked example of the level of detail expected for a dev-ready spec (see `checklists/handoff-readiness-checklist.md`). Component: an inline "Status" badge used across a task list.

## Purpose

Communicates a task's current state at a glance in list and card views. Used wherever a task appears in a compact form; the detail page uses a fuller status control, not this badge.

## Variants

| Variant | Label text | Meaning |
|---|---|---|
| `not_started` | "Not started" | Default state for a new task |
| `in_progress` | "In progress" | At least one subtask or explicit start action has occurred |
| `blocked` | "Blocked" | Owner has flagged a dependency preventing progress |
| `done` | "Done" | Marked complete |
| `overdue` | "Overdue" | Due date has passed and status is not `done` — this overrides the visual of whichever of the above states it's paired with, but the label shows both, e.g. "In progress · Overdue" |

Color is never the only signal: each variant pairs a distinct label with its color, and `overdue` additionally uses an icon (a small clock) since it can co-occur with any other variant.

## States per variant

- **Default** — as shown above.
- **Interactive (if the badge is clickable to open a status menu)**: hover (subtle background darken), focus (visible outline, keyboard-reachable), active/pressed, disabled (shown, not interactive, at 60% opacity — used when the viewer lacks permission to change status).
- **Loading** — if changing status is async: badge shows a small inline spinner in place of the icon while the update is in flight; label text stays in place so layout doesn't shift.
- **Error** — if the status change fails: badge reverts to its previous value, and a toast reports the failure (see `references/14-feedback-and-notifications.md`); the badge itself does not show an error state indefinitely.

## Content rules

- Label text is always one of the five fixed strings above — never freeform.
- Truncation: none needed, all labels are short; if a future variant has a longer label, it must not wrap within the badge — widen the badge instead of wrapping.

## Accessibility

- Badge has an accessible name matching its visible label (not just an icon).
- If interactive, it's a real button element, keyboard-focusable, and opens the status menu on Enter/Space as well as click.
- Color contrast for text against badge background meets 4.5:1 in both light and dark themes.

## Responsive

No layout change needed at any breakpoint — the badge is a fixed-height inline element that reflows naturally with its container.

## Explicitly out of scope for this component

Bulk status change across multiple selected tasks is a separate control (a toolbar action), not a property of this badge — noted here so it isn't assumed to be included.
