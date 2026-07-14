# Accessibility Checklist

Run this as a final pass before calling a design done — not as the design process itself (build accessibility in as you go per `references/08-color-and-accessibility.md`; use this list to catch what slipped through).

- [ ] Text and essential UI contrast at least 4.5:1 (3:1 for large text / non-text UI elements).
- [ ] No information is conveyed by color alone — every color-coded state has a text or icon backup.
- [ ] Every interactive element has a visible focus state, distinct from hover.
- [ ] Tab order matches visual/logical reading order.
- [ ] Every action reachable by mouse is also reachable by keyboard alone (including modals, custom dropdowns, drag interactions, hover-revealed actions).
- [ ] Touch targets are at least ~44×44px with adequate spacing between adjacent targets.
- [ ] Every form field has a persistent visible label, not just a placeholder.
- [ ] Error messages are specific and actionable, not color/position-only.
- [ ] Icon-only buttons have an accessible name, not just a visual icon.
- [ ] Images/illustrations that convey meaning have alt text; purely decorative ones are marked decorative.
- [ ] Headings are structured in logical order (not skipped or chosen for visual size alone).
- [ ] Non-user-initiated content updates (toasts, async results) are perceivable by assistive tech, not just visually.
- [ ] Large-scale or auto-playing motion has a reduced/static alternative for `prefers-reduced-motion`.
- [ ] Link text makes sense out of context (no repeated bare "click here").
- [ ] Modal/dialog focus is trapped while open and returns to the trigger on close.

If you can't verify an item directly (no contrast tool, no screen reader available in the environment), say so explicitly next to that item rather than checking it off on assumption.
