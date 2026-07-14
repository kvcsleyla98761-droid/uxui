# Heuristic Evaluation Checklist

A compact pass/fail sweep for reviewing an existing design. Pair with `references/19-usability-heuristics.md` for the reasoning behind each item, and `examples/example-design-critique.md` for how to write up findings.

- [ ] **Status visibility** — Every action produces a perceivable response (loading, success, error) within a reasonable time.
- [ ] **Plain language** — Labels, errors, and instructions use the user's vocabulary, not internal/system terms.
- [ ] **Escape hatches** — Every flow has a visible way to cancel, undo, or go back; nothing is a dead end.
- [ ] **Consistency** — Same word/icon/pattern means the same thing everywhere in this design; no silent duplicate pattern with a different look.
- [ ] **Destructive-action guarding** — Irreversible actions require deliberate confirmation; reversible ones offer undo rather than a friction-heavy confirm dialog.
- [ ] **No memory burden** — Options and context needed for a decision are visible at the point of decision, not dependent on recalling an earlier screen.
- [ ] **Scales with expertise** — A repeat/expert user isn't forced through the same slow path as a first-time user (shortcuts, defaults, bulk actions exist where warranted).
- [ ] **Signal over noise** — Every visible element earns its place for this task; nothing competes with the primary goal of the screen.
- [ ] **Actionable errors** — Every error states what happened and what to do next, in plain language.
- [ ] **Help at point of need** — Anything non-obvious has contextual help available without leaving the flow.
- [ ] **All states considered** — Loading, empty, error, and populated states are all accounted for, not just the happy path shown.
- [ ] **Naming consistency across a flow** — The same action keeps the same name through button → confirmation → resulting message.

For each unchecked item, write one line: what you observed, the concrete user impact, and (if obvious) the fix — see `references/19-usability-heuristics.md` for how to rank severity.
