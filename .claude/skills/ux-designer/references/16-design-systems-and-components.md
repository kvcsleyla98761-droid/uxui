# Design Systems and Component Reuse

Reuse is a usability feature, not just an engineering efficiency. Every existing pattern a user has already learned is one they don't have to relearn; every new one-off pattern is a small tax on the whole product's learnability.

## Check before inventing

Before designing a new component or pattern, check whether the product already has one that does the same job (a modal pattern, a table with sort/filter, a form field style, a status badge system). Reusing an existing pattern — even an imperfect one — is usually better for the user than introducing a better but different pattern in just one place, since consistency compounds across the whole product experience. Raise the imperfection as a separate conversation about improving the shared pattern, rather than silently forking it for one feature.

## When a new pattern is actually warranted

A new component is justified when the existing library genuinely has nothing that fits the job (not just "the existing one is slightly annoying to use") — for example, a genuinely new interaction the product has never needed before. When introducing something new, document it as clearly as you'd want an engineer to receive it: states, variants, and the specific decision that ruled out reusing an existing pattern.

## Token thinking

Even without a formal design system, treat recurring values as tokens rather than one-off numbers: a small fixed set of spacing values, a small fixed set of type sizes, a small fixed set of corner radii. A screen that introduces its own spacing values (14px here, 18px there, arbitrary elsewhere) instead of pulling from an existing scale is a sign the work wasn't checked against what already exists.

## Variants over duplication

When a component needs to behave slightly differently in different contexts (a button that's sometimes primary, sometimes destructive, sometimes disabled), model it as variants of one component rather than as separate near-duplicate components — this keeps future changes (like an accessibility fix) applying everywhere at once instead of needing to be repeated across copies that will inevitably drift.

## Documenting for handoff

When a design introduces or modifies a reusable component, spec its states explicitly (default, hover, focus, active, disabled, loading, error) — see `checklists/handoff-readiness-checklist.md` and `examples/example-component-spec.md`. A component spec that only shows the default state leaves every other state to be improvised by whoever implements it.
