# Interaction Patterns

Choosing the right mechanism for an action matters more than how that mechanism is styled. A well-styled wrong pattern (a destructive action one click away with no confirmation; a multi-select that doesn't support keyboard) is still broken.

## Selection

- **Single choice, few options (2–5)**: radio buttons or segmented control, all visible at once — don't hide options behind a dropdown when they'd fit on screen, since visible options are scannable and comparable.
- **Single choice, many options**: a searchable select/combobox.
- **Multiple choice**: checkboxes when options are visible together; a multi-select combobox with chips when the list is long or needs search.
- Never use a dropdown for a binary choice that could be a toggle — a toggle communicates the current state at a glance, a dropdown requires opening it to check.

## Disclosure

Show what's needed for the current decision; hide detail that's only needed conditionally, but make sure it's discoverable, not buried. Accordions, "show more," and tooltips are all disclosure mechanisms with different costs:
- **Accordion** — good for content the user compares section by section, bad for a linear task (don't accordion-ize a checkout).
- **Tooltip** — for supplementary clarification only; never put information required to complete a task inside a hover-only tooltip, since it's invisible on touch devices and to anyone not hovering.
- **Progressive disclosure within a form** — reveal a field only once its precondition is met (e.g., "other" text input appears only after selecting "Other"), so the default view isn't cluttered with inapplicable fields.

## Destructive actions

Match the friction to the reversibility and blast radius:
- **Reversible, low-impact** (archiving one item): immediate action, offer an "undo" toast rather than a confirmation dialog — confirmation dialogs for low-stakes reversible actions train users to click through them without reading, which defeats the purpose when it matters.
- **Irreversible or high-impact** (deleting an account, removing a teammate, bulk-deleting): an explicit confirmation step. For the highest-stakes actions, require typing the object's name or an equivalent deliberate act — a single "Are you sure?" click is too easy to click through on autopilot.

## Undo vs. confirm

Prefer undo-after-action over confirm-before-action whenever the action is reversible, because it doesn't interrupt the person who was already sure, while still protecting the person who wasn't. Reserve upfront confirmation for genuinely irreversible actions.

## Drag, reorder, and direct manipulation

Only introduce drag-and-drop when reordering or spatial arrangement is the actual mental model of the task (a kanban board, a priority list). Always provide a non-drag alternative (up/down buttons, a "move to position" input) for keyboard and touch accessibility — drag-only interactions exclude anyone who can't perform a precise pointer drag.

## Keyboard and focus

Every interactive element needs a reachable, visible focus state and a logical tab order (matching visual/reading order, not DOM order if they diverge). Modal dialogs trap focus inside themselves and return it to the triggering element on close. If an interaction only works with a mouse (hover-reveal actions, drag-reorder, right-click menus), it needs a keyboard-reachable equivalent.
