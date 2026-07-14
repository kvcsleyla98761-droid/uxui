# Information Architecture

IA decides where things live and what they're called before any screen gets designed. Get this wrong and no amount of visual polish fixes it — people can't use what they can't find.

## Start from tasks, not from org chart

Structure navigation and grouping around what users are trying to do, not around how the internal teams or database tables are organized. "Billing," "Team," and "Integrations" as top-level nav items reflect how users think about their account; "AccountService," "OrgUnit," and "WebhookConfig" reflect the backend. If you don't know the user-facing task language, ask, or infer it from how competitors or the product's own marketing describes the feature.

## Test placement against collision

Before adding a new item to an existing structure, ask: does something already live near here that competes for the same mental slot? Two ways to "add a teammate" (one under Team, one under Settings) is a design smell — either the new feature is genuinely distinct and should be named differently, or it should merge into the existing entry point.

## Depth vs. breadth

Prefer shallow structures for anything used often (one click from primary nav) and accept deeper nesting for things used rarely (buried two or three levels in settings is fine for "export my data as CSV"). A structure that's uniformly two levels deep everywhere usually means high-frequency actions are needlessly slow, or low-frequency ones are cluttering the top level.

## Naming

Use the noun a user would search for, not the feature's internal name. If the team calls it "Workspaces v2" internally, the nav item is still "Workspaces" (or whatever a new user would guess). When two labels are close synonyms ("Projects" vs. "Boards"), pick one and use it everywhere — a product that calls the same object two names in two menus reads as broken, not flexible.

## Sitemap sketches

For anything touching more than one existing section, sketch the structure as an indented list before wireframing:

```
Settings
├── Profile
├── Team
│   ├── Members
│   └── Roles & permissions   ← new
├── Billing
└── Integrations
```

This surfaces collisions and orphaned pages faster than prose does. Flag anything that becomes an orphan (reachable only via a link from one other page, with no nav entry) — that's usually a sign a feature was designed without deciding where it lives.
