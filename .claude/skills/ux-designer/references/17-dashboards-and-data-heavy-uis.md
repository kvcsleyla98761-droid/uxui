# Dashboards and Data-Dense UI

Dashboards fail most often not from bad visuals but from showing the wrong things prominently and the right things buried. Design the priority of information before the layout of it.

## Start from the decision, not the data available

Ask what decision or action this dashboard is meant to support, for whom, and how often they'll look at it. A dashboard for "check once a week whether anything needs attention" should be built around exceptions and anomalies; a dashboard for "monitor continuously during an active task" should be built around real-time current state. Don't default to showing everything available just because it's queryable — more metrics on screen is not more useful if it obscures the one that matters.

## Hierarchy of attention

Give the most screen space and the most prominent position (typically top-left in LTR reading order) to the single most important number or status, not to whatever's easiest to compute. Secondary detail should be visually quieter and available on demand (expand, drill-in, secondary tab) rather than competing for attention with the primary metric.

## Show state, trend, and comparison — not just a number

A raw current value ("142") is rarely enough to act on. Where relevant, pair it with context: trend over time (up/down from when), a comparison point (target, previous period, benchmark), and status framing (is this good or bad?). A number with no context forces the viewer to already know what "normal" looks like.

## Use the right chart form

Route chart-specific decisions (which chart type, color mapping, axis treatment, legends) to the `dataviz` skill rather than improvising — this file is about dashboard-level layout and information priority, not individual chart construction.

## Filters and time ranges as first-class controls

If the dashboard supports filtering or date-range selection, make the current filter state always visible (not just in an open dropdown) so the viewer never misreads a filtered view as the full picture. Persist the user's last-used filter/range on return, since most dashboard use is repeat use of the same slice.

## Density and real device testing

Data-dense layouts are especially prone to breaking on smaller screens — reason explicitly about what a dashboard degrades to on a laptop or tablet, since dashboards are often designed on large monitors and never re-checked at smaller sizes. See `15-responsive-and-mobile.md` for the general pattern; here the stakes are higher because a full table or multi-column layout has more to lose.

## Empty and error states apply here too

A dashboard with no data yet, a widget that failed to load, and a metric that's temporarily unavailable are all distinct states a dashboard needs to handle individually per-widget, not just at the page level — see `13-empty-error-loading-states.md`. A single failed widget shouldn't block the rest of the dashboard from rendering.
