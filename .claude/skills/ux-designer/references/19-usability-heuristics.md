# Usability Heuristics (for Critique)

Use this file when reviewing an existing design — a screenshot, a live page, a Figma link, or code. Work through each heuristic against the actual design rather than abstractly; cite the specific element that passes or fails.

## The heuristics

1. **Visibility of system status.** Does the interface always show what's happening — loading, saved, an error, a pending action — within a reasonable time? Flag any action with no perceivable response.
2. **Match between system and the real world.** Does it use the user's language and familiar conventions rather than internal/technical terms or unfamiliar icon meanings?
3. **User control and freedom.** Is there a clear, low-friction way to undo, cancel, or back out of anything the user didn't mean to start? Flag flows with no visible exit.
4. **Consistency and standards.** Do the same words, icons, and patterns mean the same thing everywhere in this design (and ideally, match the rest of the product)? Flag any element that duplicates an existing pattern with a different look, or reuses a look for a different meaning.
5. **Error prevention.** Are destructive or hard-to-reverse actions guarded appropriately (see `06-interaction-patterns.md`), and are likely input mistakes made hard to commit in the first place (constrained inputs, sensible defaults) rather than merely caught after the fact?
6. **Recognition rather than recall.** Are options, past choices, and needed context visible at the point of decision, rather than requiring the user to remember something from an earlier screen?
7. **Flexibility and efficiency of use.** Does the design serve a first-time user without penalizing a repeat/expert user (shortcuts, saved defaults, bulk actions) — or does it force everyone through the same slow path regardless of experience?
8. **Aesthetic and minimalist design.** Is every element on screen pulling weight for this specific task, or is there decoration/information competing with what the user actually needs right now?
9. **Help users recognize, diagnose, and recover from errors.** Do error messages state what happened in plain language and what to do next (see `09-content-design-and-microcopy.md`), rather than a raw code or a vague "something went wrong"?
10. **Help and documentation.** For anything non-obvious, is help available at the point of need (inline hint, contextual tooltip with real content, linked doc) rather than requiring the user to leave the flow and search?

## How to structure a critique

For each heuristic that's clearly relevant to this design (skip ones that don't apply rather than padding the review), state: what you observed, which heuristic it violates or satisfies, and the concrete impact on a real user in a specific situation — not just "this is bad practice." A finding is only useful if it's falsifiable and specific enough to act on. See `examples/example-design-critique.md` for the expected format, and `checklists/heuristic-evaluation-checklist.md` for a compact pass/fail sweep.

## Severity, not just a list

Rank findings by real impact, not by how easy they are to spot. A missing focus state on one icon button is real but minor; a delete action with no confirmation and no undo is severe. Lead with what would actually cause a user harm or failure, not with what's most visually obvious.
