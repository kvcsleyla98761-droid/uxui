# User Research, Personas, Jobs-to-be-Done

Research work inside a design task is almost never "go run a study." It's using what's already known — or reasoning explicitly about what's assumed — before shaping a flow.

## Frame the job, not the demographic

Skip persona theater ("Sarah, 34, busy marketing manager") unless the user's org already works that way and expects the artifact. A persona is only useful if it changes a design decision; if it's decoration, it's wasted words. Instead, state:

- **Who**: the role or relationship to the product (a first-time visitor, an admin managing five teammates, a paying customer past a refund window).
- **Moment**: what they were doing right before this screen, and what they intend to do right after.
- **Success**: the concrete outcome that ends the interaction — not "feel confident," but "sees the invoice was paid" or "knows the upload failed and why."

This single sentence — who, moment, success — should be traceable through every subsequent design decision. If a proposed pattern doesn't serve it, cut the pattern.

## Jobs-to-be-done framing

Ask what the user is "hiring" the feature to do, distinct from the feature description. A user doesn't want a "notification center," they want to know they're not missing something urgent without checking manually. Naming the underlying job prevents the design from becoming feature-shaped instead of outcome-shaped, and it exposes competing jobs (an admin managing notifications for a team has a different job than an individual triaging their own inbox — don't default to one persona's needs for both).

## When you don't know the user

If the brief doesn't say who the user is, don't invent elaborate detail — state your working assumption plainly ("assuming this is for an internal admin, not the end customer — confirm?") and proceed. A stated, checkable assumption is more useful than silence or over-specified fiction.

## Reasoning about edge-of-population users

Always reason about at least these, even briefly:
- The user doing this for the very first time (needs more guidance, more confirmation).
- The user doing this for the thousandth time (needs speed, not hand-holding).
- The user who arrived via a direct link or notification rather than in-app navigation (may lack context the rest of the flow assumes).
- The user without the "happy path" precondition (no items yet, no permission, expired session).

## Existing research inputs

If the user shares real research (interview notes, support tickets, analytics, survey results), ground the design in that material directly — quote or paraphrase specific findings rather than paraphrasing them into generic UX platitudes. Real quotes and real numbers make a stronger case for a design decision than "users want simplicity."
