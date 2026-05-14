# Stacked card mosaic

## Narrative intent

"Here are N entities of equal weight. Get an overview of the set."

A uniform mosaic of cards, each representing an independent entity (a project,
a program, a person). Cards do not relate to each other through sequence,
comparison, or hierarchy — they coexist. The reader sweeps across them to
get a feel for the breadth.

## Suits

- Programs overview (3-9 program cards)
- Projects overview (3-9 project cards)
- Team / people roster
- Workspace summary of independent entities

## When NOT to use

- Need to compare entities on the same dimensions → use `comparison`
- Need temporal order → use `timeline`
- Many homogeneous rows of data → use `data-table-dense`
- ONE entity dominates → use `hero-and-kpi-strip`

## Connection to slide_purposes

| Strong fit                       | Weak fit                                          |
|----------------------------------|---------------------------------------------------|
| `programs_overview`              | `cover_*` (mosaics are too detailed for covers)   |
| `projects_overview`              | `attention_points_overview` (use table)           |
|                                  | `program_execution` (focus on one, not all)       |

## Variants in this pattern

| ID | Density | Items | Notes |
|----|---------|-------|-------|
| _none yet_ |  |  |  |

## Guidance for adding variants

Good gaps to fill:
- **2x2 mosaic** — for 4 high-level entities (executive view)
- **2x3 / 3x3 mosaic** — for mid-density overview (6-9 entities)
- **List-style card** — vertical list of cards stacked, for when the
  number of entities exceeds what a grid can hold gracefully (>9)
- **Card with mini-status** — each card carries a status pill + key metric

Always include:
- Uniform card sizing — no special-case bigger cards (use `hero-and-kpi-strip`
  if one entity matters more)
- Clear card boundaries (border, shadow, or background contrast)
- Consistent information shape per card: name first, then optional metadata
  (owner, status, key metric) in the same order across all cards
- A graceful behavior when there are fewer entities than the grid expects
  (don't leave empty cells — re-flow or pick a different variant)
