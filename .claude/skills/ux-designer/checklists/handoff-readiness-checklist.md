# Handoff Readiness Checklist

Before calling a design "ready for engineering," confirm each of these is specified — not left for the engineer to improvise, since improvised UX decisions are how inconsistency creeps into a product.

- [ ] All required states are specified: default, loading, empty, error, populated, disabled (where relevant), and permission-limited (where relevant).
- [ ] All interactive states are specified for each control: default, hover, focus, active/pressed, disabled, and loading (for async actions).
- [ ] Every field's validation rule and error copy is written out, not just "validate the email field."
- [ ] Every destructive action's confirmation requirement is specified (immediate + undo, vs. explicit confirm) — see `references/06-interaction-patterns.md`.
- [ ] Copy is final (or clearly marked as placeholder) for every label, button, error, empty state, and confirmation — not left as lorem ipsum or "TBD."
- [ ] Responsive behavior is specified at least at the breakpoints the product actually supports — what collapses, reorders, or hides at each.
- [ ] Any new component's variants are enumerated (not just "same as X but different color") with the states above for each variant.
- [ ] Accessibility requirements from `checklists/accessibility-checklist.md` are addressed, not deferred to "we'll fix it later."
- [ ] Edge-case content is accounted for: very long text, zero items, a very large number of items, and unusual values (negative numbers, very long names) don't visibly break the layout.
- [ ] Any assumption made about a technical constraint (real-time vs. polling, rate limits, what's editable after creation) is flagged explicitly for engineering to confirm or correct.
- [ ] Analytics/telemetry needs (if applicable) are noted alongside the flow, not left to be inferred after launch.

A spec that only shows the ideal, populated, default-state screen is not handoff-ready — it's a mockup.
