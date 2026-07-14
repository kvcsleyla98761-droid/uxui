# User Flows

A flow is the sequence of screens and decisions between an entry point and an outcome. Map it before designing any single screen — screens designed in isolation tend to assume context (a prior selection, a permission, a piece of data) that the flow never actually establishes.

## What belongs in a flow map

- **Entry points** — every place this flow can start from, not just the primary one. A "create invoice" flow might start from a dashboard button, a customer page, or a reminder notification — each may need slightly different context or defaults.
- **Steps** — the screens or states the user passes through.
- **Decisions** — every branch point, including ones the user doesn't consciously make (e.g., "does this account already have a payment method on file?").
- **Exits** — where the user ends up on success, and separately, every place they can back out, cancel, or abandon partway. An abandoned multi-step form needs to leave the account in a sane state, not a half-written record.

## Format

A numbered list or simple flow diagram is enough — this is planning material, not a deliverable to polish:

```
1. User clicks "Invite teammate" (from Team page or empty-state CTA)
2. Enters email → validate format
   - invalid → inline error, stay on step 2
   - already a member → inline message, offer "resend invite" instead
   - valid → step 3
3. Picks role (default: least-privileged role, not last-used)
4. Confirms → sends invite, shows toast, returns to Team page with pending row
   - send fails → error toast, form retains entered values, no navigation
```

Note every branch resolves somewhere — nothing trails off. If you can't say what happens next, that's the part of the design that isn't done yet.

## Distinguish task flows from wayfinding flows

A **task flow** is goal-directed: the user wants a specific outcome and the flow should minimize steps between them and it (checkout, invite a teammate, submit a form). A **wayfinding flow** is exploratory: the user is browsing, comparing, or getting oriented, and the design should support looking around, not rushing to an endpoint (browsing a catalog, reviewing a dashboard). Don't apply task-flow instincts (progress bars, minimal steps, single CTA) to a wayfinding context, or vice versa.

## Common flow mistakes to check for

- A step that requires information the user hasn't been given yet (asking for a "project name" before they've seen what a project is).
- A dead end — a state with no way forward and no way back.
- An error branch that isn't drawn at all (what happens when the network call fails on step 3?).
- Silent data loss on back/cancel (a multi-step form that discards everything if you navigate away).
- A flow that assumes only the first-time path; nothing showing what a returning user sees for a flow they've completed before (e.g., re-inviting someone already invited).
