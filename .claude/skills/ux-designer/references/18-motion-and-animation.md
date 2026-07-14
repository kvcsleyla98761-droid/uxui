# Motion and Animation

In product UI, motion's job is almost always functional: showing relationships, directing attention, and softening abrupt changes — not decoration. Justify each animation by what it communicates.

## What motion is good for

- **Continuity** — showing that an element transformed into another (a card expanding into a detail view) rather than one disappearing and an unrelated one appearing, so the user's mental model of "where did that go" stays intact.
- **Directing attention** — a brief, subtle highlight on something that just changed due to a background event (a new row arriving in a live-updating list), so the user notices without an interrupting modal.
- **Communicating causality** — a button press producing an immediate, small response (even just a press-state) confirms the input was received before the fuller result appears.
- **Softening abrupt state changes** — a smooth transition between loading and populated states reduces jarring layout shift.

## What motion is not for

Don't animate purely to seem polished or alive — gratuitous entrance animations on every element, exaggerated easing, or animated illustrations that repeat on every visit add latency and cognitive noise without communicating anything. If removing an animation loses no information, it's decoration, not function, and should be the first thing cut when in doubt.

## Duration and easing

Keep functional UI transitions short — roughly 150–300ms for most interface transitions (hover, expand/collapse, page transitions in-app); longer durations start to feel like the interface is slow rather than smooth. Use easing that decelerates into the resting state (ease-out) for elements entering or settling, since it reads as natural; avoid linear motion for anything meant to feel alive.

## Never let motion block the task

An animation should never be the only way to reach a usable state — if a transition is interrupted, skipped, or the user acts again before it finishes, the interface should handle that gracefully rather than getting stuck mid-animation or queuing up a long chain of transitions the user has to sit through.

## Respect reduced-motion preferences

Provide a reduced or instant alternative for anyone with `prefers-reduced-motion` set, especially for large-scale movement (parallax, zoom, auto-playing background motion) that can cause discomfort for vestibular disorders. A cross-fade or instant state change is an acceptable reduced-motion substitute for most transitions — the underlying state change should still be communicated, just without the large-scale movement.
