# Brand CSS variables — contract

Every variant's `template.css` MUST reference the CSS variables below
instead of hardcoding colors and fonts. At render time, the post-prod
layer (Layer 4 of the architecture) prepends a `:root { ... }` block
populating these variables with the workspace's actual values.

This means **one variant works for all workspaces**. The library never
needs per-workspace duplicates.

---

## 1. Color tokens

Brand colors — workspace-specific, populated by Layer 4 per workspace.

| Variable                 | Semantic role                                    |
|--------------------------|--------------------------------------------------|
| `--brand-primary`        | Main brand color. Titles, accents, primary CTAs. |
| `--brand-accent`         | Secondary accent. Highlights, secondary CTAs.    |
| `--brand-surface`        | Card / panel background. Workspace's "paper".    |
| `--brand-surface-alt`    | Alternating row background, subtle separators.   |
| `--brand-text-primary`   | Body text color.                                 |
| `--brand-text-secondary` | Captions, labels, dimmed text.                   |
| `--brand-neutral`        | Dividers, inactive states, low-emphasis fills.   |

### Usage examples

```css
.main-title {
  color: var(--brand-primary);
  font-family: var(--font-heading);
}

.card {
  background: var(--brand-surface);
  border: 1px solid var(--brand-neutral);
}

.subtitle {
  color: var(--brand-text-secondary);
}
```

---

## 2. Status tokens

Brand-independent. Semantic colors that survive across workspaces.

| Variable           | Use for                                       |
|--------------------|-----------------------------------------------|
| `--status-success` | Done, on-track, complete (green family)       |
| `--status-warning` | At-risk, in-progress, attention (amber family)|
| `--status-danger`  | Off-track, blocked, failed (red family)       |
| `--status-info`    | Neutral information, planned (blue family)    |

### Usage examples

```css
.status-dot.status-done       { background: var(--status-success); }
.status-dot.status-progress   { background: var(--status-warning); }
.status-dot.status-blocked    { background: var(--status-danger); }
.status-dot.status-planned    { background: var(--status-info); }
```

Status semantics are universal. They never vary by workspace.

---

## 3. Typography tokens

| Variable           | Use for                                  |
|--------------------|------------------------------------------|
| `--font-heading`   | All headings (h1, h2, h3, etc.)          |
| `--font-body`      | Body text, paragraphs, labels            |
| `--font-numeric`   | Tabular numbers (KPIs, table cells)      |

The actual font stack is workspace-specific. Most workspaces use a system
font stack (`system-ui, -apple-system, ...`). The font variables let the
designer keep typography rules invariant across workspaces.

### Usage examples

```css
.main-title {
  font-family: var(--font-heading);
  font-weight: 700;
}

.kpi-value {
  font-family: var(--font-numeric);
  font-feature-settings: 'tnum';
}
```

---

## 4. What MAY be hardcoded in variant CSS

The following values are universally safe to hardcode because they describe
**structure**, not brand:

| Category       | Allowed hardcoded values                                     |
|----------------|--------------------------------------------------------------|
| Spacing        | `8px`, `16px`, `24px`, `32px`, `48px`, `64px`, `80px`        |
| Border radius  | `4px`, `6px`, `8px`, `12px`, `999px`                         |
| Border widths  | `1px`, `2px`                                                 |
| Transparency overlays | `rgba(0,0,0,0.06)`, `rgba(0,0,0,0.12)`, `rgba(0,0,0,0.04)` |
| Slide canvas   | `960px`, `540px`                                             |
| Z-index ramp   | `0`, `1`, `2`, `10`, `100` (sparingly)                       |
| Pure neutrals  | `transparent`, `currentColor`                                |

These never vary by workspace, so wrapping them in variables would add
indirection without value.

---

## 5. What is FORBIDDEN in variant CSS

| Forbidden                                  | Why                                      |
|--------------------------------------------|------------------------------------------|
| Hex codes for any brand-coupled property   | Use the brand variables                  |
| `@import url(https://fonts.googleapis...)` | No external network deps                 |
| `@font-face` with `src: url(http...)`      | No external network deps                 |
| Brand names as class names (`.apple-card`) | Variants are brand-agnostic              |
| Pure `#000` or `#fff` as identity colors   | Use `--brand-surface` / `--brand-text-*` |
| Animated gradients                         | See `_principles.md` §4                  |
| Ambient radial glow blobs                  | See `_principles.md` §4                  |

A CI check will scan variant CSS for hardcoded hex codes outside the
allow-list above. Violations block the PR.

---

## 6. How Layer 4 populates these variables

Layer 4 reads the workspace's brand profile (today maintained in
`brand_identity.md` in the backend repo) and emits a block like:

```css
:root {
  --brand-primary:        #1E1B4B;
  --brand-accent:         #F97316;
  --brand-surface:        #F9FAFB;
  --brand-surface-alt:    #FFFFFF;
  --brand-text-primary:   #1F2937;
  --brand-text-secondary: #6B7280;
  --brand-neutral:        #E5E7EB;

  --status-success: #10B981;
  --status-warning: #F59E0B;
  --status-danger:  #EF4444;
  --status-info:    #3B82F6;

  --font-heading:  system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --font-body:     system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --font-numeric:  ui-monospace, "SF Mono", Menlo, monospace;
}
```

This block is prepended to the rendered slide's CSS. The variant's own CSS
follows. CSS cascade rules ensure the variables resolve correctly.

---

## 7. Adding a new variable

If a real use-case needs a value the contract doesn't cover, the variable
gets added here BEFORE any variant uses it. Steps:

1. Open a PR to this file declaring the new variable + its semantic role.
2. Coordinate with backend to update Layer 4 to populate it per workspace.
3. Once both are merged, variants may reference the new variable.

Do NOT introduce ad-hoc variables in a variant's CSS — they would resolve
to empty at render time. The contract is the source of truth.
