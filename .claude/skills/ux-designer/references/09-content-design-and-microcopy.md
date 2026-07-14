# Content Design and Microcopy

Words are interface material, load-bearing the same way spacing and color are. Write them as part of the design, not as an afterthought once layout is settled.

## Write from the user's side of the screen

Name things by what people control and recognize, never by internal system concepts. A user manages "notifications," not "webhook subscriptions." Describe what an action does in plain terms rather than selling it — "Delete this project" rather than "Unlock a cleaner workspace."

## Naming consistency

An action keeps the exact same name everywhere it appears through a flow: the button that says "Publish," the confirmation dialog, and the resulting toast should all say "Publish"/"Published" — not "Publish," then "Are you sure you want to make this live?", then "Success!". Inconsistent naming across a single flow is one of the most common sources of user confusion, because it makes people doubt whether the action they took is the one that happened.

## Voice for actions

Default to active voice, imperative for controls ("Save changes," "Delete project"), and describe outcomes concretely. Avoid vague verbs like "Submit," "Continue," or "OK" when a specific verb is available — "Send invite" tells the user exactly what will happen; "Continue" doesn't.

## Errors

An error message does three things: says what happened, in plain language; says why, if it helps the user fix it; and says what to do next. It never blames the user, never apologizes performatively, and never uses a raw system error code or stack trace as the primary message (log the technical detail separately for support/debugging, but the user-facing text stays plain). Compare:

- Bad: "Error: Request failed (400)."
- Bad: "Oops! Something went wrong on our end, so sorry about that!"
- Good: "Couldn't save changes — the project name is already taken. Try a different name."

## Empty states

Treat an empty state as an invitation to act, not just an absence notice. State what's missing, why it matters, and the single next action to fix it. "No projects yet" alone is a missed opportunity; "No projects yet — create one to start tracking tasks with your team" plus a primary CTA does the actual job.

## Confirmations and toasts

Confirm what happened, not just that "something succeeded." "Invite sent to jane@company.com," not "Success!" A generic success message forces the user to double-check the result manually; a specific one lets them trust the interface and move on.

## Register and tone

Match tone to the product's overall voice and the moment's stakes: conversational and warm for onboarding, terse and neutral for a data table's inline validation, calm and clear (never cute) for errors and destructive-action confirmations. Sentence case for UI labels is the safer default unless the product's established style uses title case consistently.

## One job per string

Let each piece of text do exactly one job — a label labels, a hint clarifies a specific ambiguity, a helper text isn't secretly also doing validation. If a single string is trying to both describe a field and warn about a constraint, consider whether it needs to become two separate, shorter pieces of text (a label plus a hint) instead of one crowded sentence.
