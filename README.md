# Copil Design Library

Curated collection of HTML+CSS slide variants for the AirSaas slide generation
pipeline. Each variant is a frozen visual structure (HTML + CSS) plus a slot
contract (JSON metadata) describing what content fills it.

The library is **Layer 1** of the slide architecture: the asset layer. The
backend reads this repo at startup, the Planner agent picks one variant per
generation, and the Renderer fills its slots with real AirSaas data.

For the full architectural specification, see
[design-library-spec.md](../flash-agents-assistant/design-library-spec.md)
in the backend repo.

---

## Repository layout

```
copil-designs-lib/
├── README.md              ← this file
├── _principles.md         ← universal design rules every variant must respect
├── _slot_schema.md        ← reference for the slot token system
├── _brand_variables.md    ← CSS variables contract (used by Layer 4)
└── patterns/
    ├── timeline/
    │   ├── pattern.md           ← narrative intent + variants index
    │   └── timeline-v1/         ← one variant per directory
    │       ├── template.html
    │       ├── template.css
    │       ├── meta.json
    │       └── preview.png      (optional)
    ├── comparison/
    ├── metrics-grid/
    ├── hero-and-kpi-strip/
    ├── editorial-magazine/
    ├── data-table-dense/
    └── stacked-card-mosaic/
```

---

## How to add a variant

### 1. Pick the parent pattern

Open `patterns/<pattern>/pattern.md` and read the narrative intent +
guidance. Make sure your variant fills a real gap (density, layout,
information shape) and is not a near-duplicate of an existing variant.

If your idea doesn't fit any existing pattern, propose a new pattern in
a separate PR before authoring the variant.

### 2. Create the variant directory

```bash
mkdir patterns/<pattern>/<pattern>-v<N>
```

`N` is the next integer not already used inside the pattern. Variants are
**append-only** — never modify an existing variant in place once it has
served slides in production.

### 3. Author the four files

| File           | What it is                                              |
|----------------|---------------------------------------------------------|
| `template.html`| Frozen visual structure with slot tokens                |
| `template.css` | Variant styles using brand CSS variables                |
| `meta.json`    | Slot schema + planner-facing metadata                   |
| `preview.png`  | Optional 960×540 PNG render with dummy data             |

Conventions:

- HTML must include the standard slide skeleton (`.slide`, `.top-bar`,
  `.header-zone`, `.content-zone`, `.footer-bar`).
- HTML must include the audit tag as the first child of `.content-zone`:
  `<!-- design_pattern: <variant-id> -->`
- CSS must reference brand CSS variables (see `_brand_variables.md`) —
  never hardcode hex codes for brand-coupled values.
- Slot tokens follow the spec in `_slot_schema.md`. No `{{#if}}`,
  no `{{#each}}`, no Handlebars block syntax.

### 4. Add a row to the pattern's variants table

Open `patterns/<pattern>/pattern.md` and add a row to the variants index.

### 5. Open a PR

A typical PR is 4 new files + 1 line touched in `pattern.md`. Shared files
(`README.md`, `_principles.md`, `_slot_schema.md`, `_brand_variables.md`)
should NEVER be modified in a variant PR — those are separate changes.

---

## Dev workflow

To iterate on a variant locally without pushing every change:

1. Clone this repo somewhere on your machine.
2. In the backend `.env`, set:
   ```
   DESIGN_LIBRARY_LOCAL_PATH=/path/to/your/clone/copil-designs-lib
   ```
3. Restart `langgraph dev`.
4. Edit your variant files. The next slide generation reads from your
   local clone — no commit, no push, no backend restart needed.

When you're happy with the variant, push to a branch and open a PR.

---

## Append-only versioning — the short rules

| Change                                           | Allowed?              |
|--------------------------------------------------|-----------------------|
| Fix a typo in the HTML                           | ✅ in-place           |
| Tweak a color or spacing pixel                   | ✅ in-place           |
| Add/remove/rename a slot                         | ❌ → new variant      |
| Change the visual structure of the variant       | ❌ → new variant      |
| Replace a variant entirely                       | ❌ → new variant + deprecate old |

Variants that have rendered slides in production are referenced by their
audit tag forever. Modifying them in place causes silent visual drift
when those slides regenerate.

---

## Deprecating a variant

To retire a variant:

1. Ship the replacement first.
2. In the old variant's `meta.json`, set:
   ```json
   "lineage": {
     "deprecated": true,
     "replacement_id": "<new-variant-id>"
   }
   ```
3. The Planner will stop picking it. The Renderer still serves it if
   explicitly referenced (so old slides keep working).

Deprecated variants are **never deleted** from the repo.

---

## Help

- Architecture questions → backend engineering (Damian, Bertran)
- Design rules / style decisions → design owner
- Slot system or meta.json schema → see `_slot_schema.md` and
  `design-library-spec.md`
