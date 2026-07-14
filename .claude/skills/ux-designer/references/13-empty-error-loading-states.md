# Empty, Error, and Loading States

A screen isn't designed until all of its states are. The happy-path-populated view is often the least frequently seen state in practice — new users see empty, slow connections see loading, and everyone eventually sees an error.

## The minimum state set for any dynamic screen

1. **Loading** — first load, before any data has arrived.
2. **Empty** — successfully loaded, zero items.
3. **Populated** — the normal case.
4. **Error** — the request failed.
5. **Partial/permission-limited** — some items are hidden or restricted (if relevant to this screen).

Treat all five as part of one design task, not an afterthought once "the real screen" is done.

## Loading

Prefer skeleton screens that mirror the eventual layout over a generic spinner when the load is likely to take more than an instant — a skeleton sets accurate expectations about what's coming and reduces perceived wait time. For very short loads (under ~300ms), avoid a loading flash altogether; a state that appears and disappears too fast to read is just visual noise. Never let a stale/previous view sit on screen indeterminately with no indication that new data is loading — the user needs to know whether what they're looking at is current.

## Empty

Distinguish *why* it's empty, since the right message differs:
- **Never had any data** (new user/new workspace): onboarding-flavored, explain what this area is for and offer the primary action to create the first item.
- **Filtered to zero results** (search/filter produced nothing): explain that filters are active and offer to clear them — don't show the same "create your first X" message here, since the user likely has data, just not matching the current filter.
- **Cleared/emptied by the user's own action** (inbox zero, all tasks done): can be a positive, even celebratory state rather than a call to action — this is a good state, not a problem to solve.

## Error

State what happened in plain language, and offer a concrete next step — retry, go back, contact support — rather than leaving the user stuck. Distinguish recoverable errors (network hiccup — offer retry) from terminal ones (record was deleted by someone else — explain and redirect, retry won't help). Never let an error silently fail to nothing (a button that does nothing visible when the request errors) — that's worse than an ugly error message, because the user doesn't know anything went wrong at all.

## Partial data / permission limits

If some items are hidden due to permissions or filters the user didn't set, say so rather than silently showing fewer items than exist — "3 items hidden — you don't have access" prevents the user from concluding the data doesn't exist at all.

## Consistency across states

Keep layout structure stable across states where possible (same header, same primary action position) so switching between loading → populated → error doesn't cause a jarring layout shift — this also reduces the work needed to design each state, since only the content region changes.
