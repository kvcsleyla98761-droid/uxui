# Wireframing and Fidelity

Fidelity is a tool for answering a specific question, not a default level of effort. Pick the lowest fidelity that answers the question at hand.

## Match fidelity to the decision being made

- **Deciding if the flow makes sense at all** — low fidelity: boxes, labels, arrows. Describe layout in prose or ASCII rather than pixel-precise mockups. Spending visual effort here is wasted if the flow itself gets reworked.
- **Deciding if a layout handles real content** — medium fidelity: real (or realistic) copy and data lengths, actual component boundaries, no color/type polish. This is where you catch "the design only works for a 3-word title" problems.
- **Deciding if the visual language is right** — high fidelity: this is where `frontend-design` guidance applies — real type, color, spacing.

Don't jump straight to high fidelity for a flow that hasn't been validated — polishing a screen that gets deleted in the next round is wasted work, and worse, polish makes reviewers focus on color and font instead of the structural problems that actually matter at that stage.

## Describing a wireframe in text

When you can't produce an image, describe layout precisely enough that someone could redraw it:

```
Header: logo (left), search (center, 480px max), avatar menu (right)
Body: left sidebar (240px, nav list) | main content (flex, max 960px)
  Main content top: page title + primary action button (right-aligned)
  Below: filter bar (chips, horizontal scroll on mobile)
  Below: table, 6 columns — checkbox, name, status (badge), owner, updated, actions (kebab)
Empty state (0 rows): centered illustration placeholder + "No projects yet" + primary CTA
```

Naming components (table, chips, kebab menu) rather than hand-drawing every pixel keeps this fast and lets an engineer map it directly to existing design-system pieces.

## Annotate intent, not just layout

A wireframe alone doesn't say why something is placed where it is. Add short annotations for anything non-obvious: "sort defaults to most-recently-updated, not alphabetical, because most users are working on something they touched today" is worth one line next to the wireframe — it prevents an engineer or reviewer from silently changing the default later without knowing it was a deliberate choice.
