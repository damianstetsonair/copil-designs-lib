# Metrics grid

## Narrative intent

"Here's a snapshot of multiple equally-weighted metrics — read them together
to understand the overall state."

A grid of uniform KPI cards. Each card carries a number, a label, and
optionally a trend or comparison context. No metric dominates — the value
is in the collective view.

## Suits

- KPI dashboards (4-9 metrics)
- Status overviews of multiple dimensions
- Scorecards (program health, project health)
- Quarterly numbers summary

## When NOT to use

- ONE metric dominates the narrative → use `hero-and-kpi-strip`
- Metrics need ordering / sequence → use `timeline`
- Mostly qualitative content → use `editorial-magazine`
- Comparing entities across the same metrics → use `comparison`

## Connection to slide_purposes

| Strong fit              | Weak fit                                          |
|-------------------------|---------------------------------------------------|
| `programs_overview`     | `cover_*` (too detailed for a cover)              |
| `projects_overview`     | `attention_points_overview` (lists, not metrics)  |
| `program_execution`     |                                                   |

## Variants in this pattern

| ID | Density | Items | Notes |
|----|---------|-------|-------|
| _none yet_ |  |  |  |

## Guidance for adding variants

Good gaps to fill:
- **2x2 grid** — for executive scorecards (4 top-level KPIs)
- **3x2 / 3x3 grid** — for mid-density dashboards (6-9 KPIs)
- **Card-with-trend** — KPI value + delta indicator (▲ +12% / ▼ -3%)
- **Card-with-mini-chart** — KPI value + 30-day sparkline (advanced)

Always include:
- A large, scannable value as the dominant element per card
- A short label below the value (never above — the value should land first)
- Consistent card sizing across the grid (no special-case bigger cards;
  if one matters more, use `hero-and-kpi-strip` instead)
