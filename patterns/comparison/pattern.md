# Comparison

## Narrative intent
"Here are N options side by side. Here's how they differ."

## Suits
- Projects compared head-to-head (2-3 projects from a SmartView)
- Alternatives or options under evaluation
- Trade-off analysis (cost vs scope, speed vs quality)
- Multi-team or multi-program snapshots side by side

## When NOT to use
- Items have a temporal relationship -> use `timeline`
- One item dominates the narrative -> use `hero-and-kpi-strip`
- Comparing more than 4 items -> use `data-table-dense` or `stacked-card-mosaic`
- Items are a ranked list (1st, 2nd, 3rd) -> use a ranking-specific pattern

## Connection to slide_purposes
Strong fit: `cover_smartview`, `project_execution`
Weak fit: `cover_project` (avoid - single project doesn't need comparison)

## Variants in this pattern

| ID              | Density | Items | Notes                                            |
|-----------------|---------|-------|--------------------------------------------------|
| comparison-v1   | medium  | 2-3   | vertical cards, position-coded inner borders     |

## Guidance for adding variants
- New variants should fill density or layout gaps: a high-density variant
  for 4 items, a horizontal-row layout, a status-driven coloring variant.
- Always preserve the "denote difference" principle: cards must be
  visually distinguishable at a glance (color, shape, or weight).
- Keep slot shapes consistent across variants where possible to make
  the planner's job easier (cards with name + owner + metric + status
  is a good base).