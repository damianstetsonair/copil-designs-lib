# Timeline

## Narrative intent

"These things happen in this order. Here's where we are."

A linear sequence of events along an axis (usually time), with each event
having a discrete state. The reader's eye follows the sequence and reads
status along the way.

## Suits

- Project milestones with target dates and statuses
- Roadmap phases (Q1 / Q2 / Q3 / Q4)
- Historical / chronological progression
- Sequential project events with discrete states (planned → done)

## When NOT to use

- Items have no temporal or ordinal relation → use `stacked-card-mosaic`
- One item dominates the narrative → use `hero-and-kpi-strip`
- Comparing N alternatives side by side → use `comparison`
- High-volume data (>8-10 items) → use `data-table-dense`

## Connection to slide_purposes

| Strong fit              | Weak fit                                              |
|-------------------------|-------------------------------------------------------|
| `program_execution`     | `cover_*` (timelines are too detailed for covers)     |
| `project_execution`     | `attention_points_overview` (use comparison or table) |

## Variants in this pattern

| ID | Density | Items | Notes |
|----|---------|-------|-------|
| _none yet_ |  |  |  |

## Guidance for adding variants

Good gaps to fill:
- **Vertical orientation** — for sequences with >5 items or long labels
- **High density variant** — for milestone-heavy execution slides (6-8 items)
- **Branching timeline** — for phase/sub-phase hierarchies (advanced)
- **Compact label-only** — when status matters more than dates

Always include:
- Visible status indication (dots, pills, or color-coded labels)
- A date or order indicator per item
- Room for empty / "planned" states without breaking the visual rhythm
