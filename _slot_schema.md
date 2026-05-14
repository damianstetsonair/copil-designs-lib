# Slot schema — reference

Slots are the contract between a variant's HTML and the Planner agent.
The designer authors slot **structure** (in `template.html`) and slot
**contracts** (in `meta.json`). The Planner picks AirSaas bindings to fill
each slot. The Renderer substitutes slot tokens with the picked bindings.

The designer never authors bindings directly. They are runtime decisions.

---

## 1. Slot tokens in `template.html`

Two token shapes, no others:

| Token                       | Meaning                                            |
|-----------------------------|----------------------------------------------------|
| `{{slot:name}}`             | Single-value slot (text, date, number, enum)       |
| `{{slot:list.field}}`       | Field of a list slot (used inside `data-slot-row`) |

### Examples

```html
<h1 class="main-title">{{slot:title}}</h1>
<p class="subtitle">{{slot:subtitle}}</p>
<div class="date-box">{{slot:date}}</div>

<ol data-slot="items" data-min="3" data-max="6">
  <li data-slot-row>
    <span class="label">{{slot:items.label}}</span>
    <span class="date">{{slot:items.date}}</span>
  </li>
</ol>
```

### Forbidden in `template.html`

- `{{#if ...}}` / `{{/if}}` — conditionals
- `{{#each ...}}` / `{{/each}}` — loops
- `{{#unless ...}}`, `{{else}}`, `{{#with ...}}` — any Handlebars block syntax
- Direct AirSaas bindings (`{{project.name}}`) — those are runtime output of
  the Renderer, never authored

If a slot may be empty, declare `"required": false` in `meta.json`. The
Renderer handles optional slots by omitting them when no binding is mapped.

---

## 2. List expansion via `data-slot-row`

Lists are expressed as a **single repeatable block** inside a container that
declares the list slot:

```html
<ol class="timeline"
    data-slot="items"
    data-min="3"
    data-max="6">

  <li class="timeline-item" data-slot-row>
    <span class="label">{{slot:items.label}}</span>
    <span class="date">{{slot:items.date}}</span>
  </li>

</ol>
```

The Renderer:

1. Reads `data-slot="items"` to know which list slot this is.
2. Duplicates the `data-slot-row` element N times, where N is the number of
   items the Planner mapped (clamped to `data-max`).
3. For each duplicate, substitutes `{{slot:items.label}}` with the
   corresponding binding for that item index.

### Rules for `data-slot-row` blocks

- Exactly **one** `data-slot-row` element per list slot. The Renderer will
  not handle two row variants per list.
- The row element must reference all the fields declared in
  `item_shape` (in `meta.json`). Missing fields fail validation.
- The container must declare `data-min` and `data-max` matching
  `min_items` / `max_items` in `meta.json`.

### Data overflow

- If the brief has fewer than `data-min` items, the Planner rejects this
  variant entirely (picks another).
- If the brief has more than `data-max`, the Planner truncates to `data-max`
  in its `slot_bindings`. The variant never sees the extras.

---

## 3. Slot types

Declared in `meta.json` under `slots[].type` (and inside `item_shape`).

| Type        | What it represents                                  |
|-------------|-----------------------------------------------------|
| `text`      | Single-line text                                    |
| `multiline` | Multi-line text (paragraphs, descriptions)          |
| `date`      | Date value (Layer 4 formats per locale)             |
| `number`    | Numeric value with optional formatting              |
| `enum`      | Bounded set of allowed string values                |
| `list`      | Repeating items with their own `item_shape`         |
| `binding`   | Direct pass-through to an AirSaas binding (rare)    |

### Type-specific constraints

| Type                | Allowed constraint fields           |
|---------------------|-------------------------------------|
| `text`, `multiline` | `max_chars`                         |
| `number`            | `format` (`integer`, `currency`, `percentage`) |
| `enum`              | `values` (array of allowed strings) |
| `list`              | `min_items`, `max_items`, `item_shape` |
| `binding`           | (none)                              |

---

## 4. Common slot fields (all types)

| Field          | Type     | Required | Purpose                                    |
|----------------|----------|----------|--------------------------------------------|
| `id`           | string   | yes      | Slot identifier (must match HTML token)    |
| `type`         | enum     | yes      | See type system above                      |
| `required`     | bool     | yes      | Whether absence breaks the variant         |
| `binding_hint` | string   | no       | Suggested default binding (see §6)         |
| `description`  | string   | no       | Free-text help for the designer            |

---

## 5. `item_shape` for list slots

`item_shape` is a map of field-id → slot definition (recursive). Each field
follows the same schema as a top-level slot, except its `binding_hint` is
relative to the parent (use `[i].field` notation).

Example:

```json
{
  "id": "items",
  "type": "list",
  "required": true,
  "min_items": 3,
  "max_items": 6,
  "binding_hint": "project.milestones",
  "item_shape": {
    "label": {
      "type": "text",
      "max_chars": 32,
      "binding_hint": "[i].name"
    },
    "date": {
      "type": "date",
      "binding_hint": "[i].target_date"
    },
    "status": {
      "type": "enum",
      "values": ["done", "in-progress", "planned"],
      "binding_hint": "[i].status"
    }
  }
}
```

The `[i]` token expands to `[0]`, `[1]`, … at render time.

---

## 6. `binding_hint` — what it is and what it isn't

`binding_hint` is a **suggestion**, not a decision.

- The Planner reads the hint as the default mapping for the slot.
- The Planner can override the hint if the brief asks for something else.
- If the hint references a binding that no longer exists in the workspace
  vocabulary (the AirSaas data catalog), the Planner self-corrects.

### Syntax

- A single path: `"binding_hint": "project.name"`
- A pipe-separated list of fallback options: `"binding_hint": "project.name | program.name"`
  The Planner picks the first one that exists in the available data.
- Inside `item_shape`: relative path with `[i]`: `"binding_hint": "[i].name"`

### Where the paths come from

Paths must reference entries in the workspace vocabulary
(`workspace_vocabulary.md`, maintained in the backend repo). At startup,
the loader validates every `binding_hint` against the vocabulary. Stale
hints produce warnings, not failures — the Planner self-corrects.

---

## 7. End-to-end flow of one slot

```
template.html               meta.json              Planner output           Renderer output
─────────────               ─────────              ──────────────           ───────────────
{{slot:title}}        →     {                →     {                  →     {{project.name}}
                              "id": "title",         "slot_bindings":              │
                              "type": "text",          "title":                    ▼
                              "binding_hint":          "project.name"          (frontend
                              "project.name"         }                         resolver replaces
                            }                                                  this with the actual
                                                                               project name at
                                                                               render time)
```

The variant template has the slot. The metadata declares the slot's shape.
The Planner decides which binding fills the slot. The Renderer substitutes.
The frontend resolves the final string.

Four indirections. Sounds like a lot — but each one earns its keep:

1. **Slot in HTML** → variants are content-agnostic
2. **Slot contract in meta** → planner can reason about fit
3. **Planner decision** → same variant serves different briefs
4. **Frontend resolution** → values stay live, formatted per locale and brand
