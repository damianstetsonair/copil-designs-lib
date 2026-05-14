# Universal design principles

These rules apply to **every variant** in this library. They are constraints
the variant must respect, not prescriptions for what it should look like.

A PR that violates any of these is blocked at review.

---

## 1. Palette discipline

- All colors must reference CSS variables defined in `_brand_variables.md`.
- The only hex codes allowed inside a variant's CSS are **structural neutrals
  that never vary by brand**: transparent (`#0000`), pure black for overlays
  (`#000`), pure white for explicit highlights (`#fff`). Even these are
  discouraged — prefer `rgba(...)` overlays when possible.
- Status colors (success/warning/danger/info) must use the `--status-*`
  variables, not the brand palette. Status semantics are brand-independent.
- Workspace catalog colors (project status hues, mood colors) are resolved
  by Layer 4 at render time, not by the variant.

## 2. Typography

- Headings: `var(--font-heading)`, weight 600 or 700.
- Body: `var(--font-body)`, weight 400 or 500.
- Numbers in tables / KPIs: `var(--font-numeric)` with
  `font-feature-settings: 'tnum'` for tabular alignment.
- Minimum font size on the 540px-high slide canvas: **11px**. Anything below
  is illegible at presentation scale.
- Maximum heading size: **44px**. Above that, type starts to compete with
  layout — break it into multiple elements.
- Use negative letter-spacing on large headings (`letter-spacing: -0.02em` to
  `-0.04em`). Do not apply to body text.

## 3. Density

Variants must declare their density in `meta.json`. The declared density
must match the visual reality:

| Density | Content blocks | Whitespace gaps | Typical use            |
|---------|----------------|-----------------|------------------------|
| light   | 3-5            | 48-80px         | covers, hero slides    |
| medium  | 5-8            | 24-48px         | execution, status      |
| high    | 8+             | 8-16px          | tables, dashboards     |

If a variant's density does not match its declared category, the Planner
will mis-pick it. Reviewers should eyeball this.

## 4. Depth (shadows, glows, blur)

**Allowed**:
- Subtle elevation on cards: `0 1px 3px rgba(0,0,0,0.06)` or similar.
- 1px hairlines: `1px solid rgba(0,0,0,0.06)` for separators.
- Subtle backdrop blur on chrome (top-bar, footer) only.

**Forbidden**:
- Glow effects on content surfaces (`box-shadow: 0 0 40px rgba(99,99,255,0.3)`).
- Ambient radial gradients ("aurora blobs") anywhere.
- Animated gradients of any kind.
- Heavy drop shadows (`0 20px 60px rgba(0,0,0,0.4)`).
- Glass / frosted-glass effects on content cards.

## 5. Corners

| Element              | Border radius            |
|----------------------|--------------------------|
| Cards, panels        | 8-12px                   |
| Pills, badges        | 999px (full pill)        |
| Buttons              | 6-8px                    |
| Inputs               | 4-8px                    |
| Status dots          | 50% (perfect circle)     |

Sharp 0px corners are forbidden on any interactive-looking element.

## 6. Grid and spacing

- Base grid unit: **8px**. All spacing should be a multiple (8, 16, 24, 32, 48, 64, 80).
- Use **margin** for inter-component spacing, **padding** for intra-component.
- Slide canvas is fixed at 960×540. Variants must not assume responsiveness.
- Content zone (the area inside `.content-zone`) is approximately
  912×440 after the header and footer take their share. Stay inside.

## 7. Tone

- Headings: declarative, not promotional. "Q3 revenue declined 14%" not
  "Revenue insights for Q3!".
- Numeric values: always include their unit or context. "65%" not "65".
- Status labels: never editorialize. Use the catalog's defined labels.

## 8. Anti-patterns (never ship a variant that does any of these)

- Hardcoded brand names ("Apple-style", "Linear-style") as class names.
- Decorative emoji as functional markers (✅ ❌ 🚀) — use status dots.
- SVG illustrations of people, characters, or scenes as identity.
- Pure-black (`#000000`) backgrounds or pure-white (`#ffffff`) with no
  reference to the brand surface variables.
- Neon accent colors (cyan, magenta, electric green) not declared in any
  workspace brand profile.
- External font imports (Google Fonts, CDN). Use system stacks via the
  typography variables.
- External image URLs (no `<img src="https://...">`). Future image slots
  will use explicit binding paths.
- More than 4 distinct hues in a single variant (counting the brand palette
  AND the status palette together).

## 9. Accessibility minimums

- Text contrast against its background must clear WCAG AA (4.5:1 for body,
  3:1 for large headings). This is the designer's responsibility, not the
  Planner's.
- Status communication must not rely on color alone — pair the color with
  a shape, icon, or label.
- Interactive-looking elements (buttons, pills) must have visible
  boundaries — no "ghost" buttons relying on hover.

## 10. When in doubt

Ask: "would this still work if the workspace switched to a totally different
brand palette tomorrow?" If yes, the variant is doing it right. If no, brand
coupling has leaked somewhere — find it and replace with a CSS variable.
