# Onboarding and First-Run

Onboarding's job is to get a new user to their first real success as fast as possible — not to explain every feature. Every screen that delays that first success needs to earn its place.

## Prefer showing over telling

A guided tour of tooltips pointing at UI elements is rarely as effective as letting the user perform one real, meaningful action immediately, with just-enough contextual guidance at the moment it's needed. Design the first-run experience around "get them to do the one thing this product is for," not "explain the whole product."

## Reduce to the essential

Ask, for every piece of information requested during signup/setup: is this needed before the user's first real action, or can it be deferred until it's actually relevant (billing details deferred until the free tier limit is hit; profile photo deferred until they visit their profile)? Front-loaded setup steps are one of the largest sources of onboarding drop-off.

## Empty states are part of onboarding

The first time a user sees a list, dashboard, or workspace, it's empty. That empty state is a primary onboarding surface — see `13-empty-error-loading-states.md` — and should carry the same "get to first success" responsibility as any dedicated onboarding screen, since many users skip explicit tours and land straight in the empty product surface.

## Progressive disclosure of complexity

Show a simple, usable default configuration first, and reveal advanced options only once the user has succeeded with the basics or explicitly asks for more. Don't front-load every configuration option a power user might eventually want — that serves nobody's first five minutes well.

## Returning users are not new users

Onboarding elements (tours, welcome banners, checklists) should have a clear exit and should not resurface for a user who has already completed the flow, connected the integration, or otherwise demonstrated they don't need it. A dismissed onboarding checklist reappearing on every login erodes trust fast.

## Measuring the moment of value

Where possible, identify the specific action that constitutes "aha" for this product (sent the first message, saw the first synced record, invited the first teammate) and design the onboarding path to reach that action in as few required steps as the product genuinely allows — treat every step between signup and that moment as a candidate for removal or deferral.
