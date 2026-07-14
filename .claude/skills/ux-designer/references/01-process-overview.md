# Process Overview

This file exists to route you to the right depth of process. Most requests don't need the full sequence below — read "Read the request before choosing a mode" in `SKILL.md` first.

## The full sequence, when a feature genuinely needs it

1. **Frame the job.** Who, what moment, what counts as success. `02-user-research.md`.
2. **Place it.** Where it lives in the product's structure. `03-information-architecture.md`.
3. **Flow it.** Steps, branches, exits. `04-user-flows.md`.
4. **Sketch it.** Enough fidelity to test the flow, no more. `05-wireframing-and-fidelity.md`.
5. **Interact with it.** Pick the right mechanism for each action. `06-interaction-patterns.md`.
6. **State it.** Loading, empty, error, populated, permission-denied. `13-empty-error-loading-states.md`.
7. **Word it.** Labels, copy, confirmations. `09-content-design-and-microcopy.md`.
8. **Style it.** Only after the above is settled. `07-visual-design-and-typography.md`, pair with `frontend-design` skill.
9. **Check it.** Accessibility, responsiveness, heuristics. `08-color-and-accessibility.md`, `15-responsive-and-mobile.md`, `19-usability-heuristics.md`.

## When to skip steps

- **Small, isolated UI change** (one component, one screen, no new navigation): skip IA and flow mapping, go straight to states and interaction pattern.
- **Copy-only request**: skip everything except `09-content-design-and-microcopy.md` and whichever state file is relevant.
- **Critique of existing work**: skip the whole build sequence, go to `19-usability-heuristics.md` and `checklists/heuristic-evaluation-checklist.md`.
- **Dashboard or data-heavy screen**: the sequence still applies, but read `17-dashboards-and-data-heavy-uis.md` first since density changes the answer at almost every step.

## Signs you're over-processing a simple request

If the user asked for one button's behavior and you're drafting personas, stop. Match the ceremony to the size of the decision. A one-line copy fix doesn't need a flow diagram; a new checkout step does.
