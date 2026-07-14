# Forms and Inputs

Forms are where usability failures compound — a small friction repeated across many fields, or one wrong validation rule, blocks the entire task.

## Ask for the minimum

Every field is a cost. Before including a field, ask whether the task can complete without it, whether it can be inferred or defaulted instead of asked, and whether it can be deferred to later (asked only when actually needed, e.g., billing address deferred until checkout rather than at signup). Long forms up front, especially at signup, are one of the most common sources of silent drop-off.

## Group and order by the user's mental model

Order fields the way a person would naturally think through the task, not the way the database schema is organized. Group related fields visually (with spacing or a section label) so the form reads as a small number of decisions rather than an undifferentiated list of inputs.

## Labels and placeholders

Every field has a persistent, visible label — placeholder text is not a substitute, since it disappears on input and is often skipped by screen readers or has poor contrast by default. Use placeholder text only for a format example ("e.g., jane@company.com"), never for the field's identity.

## Validate at the right moment

- Format errors (invalid email syntax): validate on blur, not on every keystroke — validating too eagerly punishes normal typing (flagging "j" as an invalid email before the user finishes).
- Availability/uniqueness (username taken): validate on blur or submit, with a clear loading indicator if it requires a network round-trip.
- Cross-field validation (end date before start date): validate on submit, or on blur of the second field once both have values.
Never validate only on submit for a long form — a person who fills out fifteen fields and only then discovers field three was wrong loses far more than someone caught immediately.

## Error placement and specificity

Show the error next to the field it concerns, not only in a summary banner at the top (a top summary is a good addition for long forms, but shouldn't be the only signal). State exactly what's wrong and what satisfies the constraint: "Password must be at least 8 characters" beats "Invalid password."

## Defaults

Pre-fill or pre-select the value most users want, but never pre-select a destructive or costly option (don't default a delete confirmation to focused/selected such that pressing Enter reflexively confirms it). A safe, reversible, common choice is a good default; an irreversible or unusual one is not.

## Multi-step forms

Show progress (a step indicator or fraction) so the user can gauge remaining effort. Preserve entered values across steps, including on back-navigation and on validation failure — never make a user re-enter data because of an error elsewhere in the form. Allow saving a partial draft for anything long enough to plausibly be abandoned and resumed later.

## Input types matter

Use the semantically correct input type and attributes (email, tel, number, date) so mobile keyboards and browser autofill work correctly, and so assistive technology announces the field correctly. Don't build a fully custom control (a custom dropdown, a custom date picker) unless the native control genuinely can't do the job — custom controls routinely lose keyboard and screen-reader behavior that native elements get for free.
