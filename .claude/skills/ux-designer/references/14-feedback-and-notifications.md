# Feedback, Confirmations, and Notifications

Every action a user takes needs a perceivable response. Silence after a click reads as broken, even if the action actually succeeded on the backend.

## Match feedback strength to action stakes

- **Trivial, instant, reversible** (toggling a setting): a subtle inline state change is enough — no toast needed for every single click, since over-notifying trains users to ignore all of it.
- **Meaningful but not urgent** (saved a form, sent an invite): a toast or inline confirmation that names the specific outcome ("Invite sent to jane@company.com").
- **Destructive or high-stakes**: confirmation before the action (see `06-interaction-patterns.md`) plus explicit confirmation after.
- **Long-running/async** (an export, a bulk operation): a persistent progress indicator, not a toast that disappears before the operation is done — and a way to find the result later if the user navigates away before it finishes.

## Toasts

Auto-dismiss for purely informational confirmations; keep visible with a manual dismiss for anything requiring an action (an "Undo" toast must stay long enough to realistically be clicked, and should not stack so many other toasts on top of it that it becomes hard to reach). Never put information the user needs to act on immediately in a toast that disappears in a few seconds — critical information belongs somewhere persistent.

## Notifications (cross-session)

Distinguish notifications that require action from those that are purely informational, and let users tell the difference at a glance (badge/styling) rather than making them open every notification to find out. Group or digest high-frequency, low-urgency notifications rather than sending one interruption per event — a design that pings the user for every minor update trains them to ignore the channel entirely, which defeats its purpose for the rare notification that actually matters.

## Progress indication

For a process with known duration or clear steps, show determinate progress (a percentage, a step count) rather than an indeterminate spinner — people tolerate waiting much better when they can see it's moving toward an end. Reserve indeterminate spinners for genuinely unknown-duration waits.

## Silence is a signal too

Not every interaction needs explicit feedback — a well-designed interface communicates success partly through the obvious result of the action itself (a message that was sent now appears in the thread; feedback doesn't need to also announce "message sent!" on top of that visible result). Add explicit feedback where the result isn't immediately visible or where confirmation reduces anxiety about an important action; skip it where the result already speaks for itself.
