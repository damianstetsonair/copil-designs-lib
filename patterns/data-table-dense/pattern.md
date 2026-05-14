# Data table dense

## Narrative intent

"Here's a uniform tabular grid of comparable rows. Read down a column or
across a row to find what matters."

A grid of N rows × M columns of homogeneous data. Every row has the same
shape; every column carries the same kind of value. The reader navigates
the grid rather than following a narrative.

## Suits

- Risk registers (attention points list with severity / urgency)
- Decision logs
- Milestone tables (when there are too many for timeline)
- AP / RAID lists
- Member rosters / responsibility matrices

## When NOT to use

- Few items (<5 rows) → use `comparison` or `stacked-card-mosaic`
- Storytelling / qualitative content → use `editorial-magazine`
- Single dominant value → use `hero-and-kpi-strip`
- Sequential events with state → use `timeline`

## Connection to slide_purposes

| Strong fit                       | Weak fit                                        |
|----------------------------------|-------------------------------------------------|
| `attention_points_overview`      | `cover_*` (covers should focus, not tabulate)   |
| `decisions`                      | `program_execution` (use mixed view)            |
| `projects_overview` (large N)    |                                                 |

## Variants in this pattern

| ID | Density | Items | Notes |
|----|---------|-------|-------|
| _none yet_ |  |  |  |

## Guidance for adding variants

Good gaps to fill:
- **3-column table** — for AP lists (title, severity, owner)
- **5-column table** — for richer logs (title, type, status, date, owner)
- **Severity-color-coded rows** — leftmost column carries a colored bar
  matching the severity status
- **Compact dense table** — 8-12 rows, small typography (still ≥ 11px),
  for thorough lists

Always include:
- Visible column headers with consistent typography
- Zebra striping or hairline separators between rows (use `--brand-surface-alt`)
- Tabular numbers (`--font-numeric`) for any column carrying values
- Row truncation rule when content overflows the column width
- Empty-cell treatment that doesn't break the grid (use an em-dash, not blank)
