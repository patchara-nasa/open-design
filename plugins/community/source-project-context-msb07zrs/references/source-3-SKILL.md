---
name: research-data-system
description: Apply the Research Data System design language — institutional, evidence-led Thai university KPI dashboards (MHESI อว., target vs actual). Use when generating dashboards, data tables, KPI cards, evidence registers, or any UI for this brand.
user-invocable: true
---

# Research Data System — usage skill

When generating UI under this system, follow `DESIGN.md` in this project as the
authoritative reference and bind `colors_and_type.css` verbatim as the token layer.

## What is inside

- `DESIGN.md` — full system documentation: product context, color, type, spacing,
  layout, components, motion, voice, anti-patterns.
- `colors_and_type.css` — token + base-type layer, verbatim from the source `:root` blocks.
- `ui_kits/app/kit.css` — component layer extracted class-for-class from the source screens,
  with an applied mini-dashboard (`ui_kits/app/index.html`) and four focused component pages.
- `preview/` — focused review cards: colors-primary, typography-specimens, spacing-tokens,
  radius-shadows, components-buttons, brand-assets, applied-surfaces.
- `assets/brand-mark.svg` — vectorized brand mark; `context/provenance.md` — evidence map.
- Preserved source screens at project root: `index.html`, `kpi-dashboard.html`,
  `kpi-detail.html`, `kpi-faculty.html`.

## Source context

Built from source project `7f965e01-731b-44fa-aeb9-261cce715d4e` ("New Research Data
System Design"). The product is a Thai university research-performance system reporting
MHESI (อว.) KPIs to the President and university council: target vs actual on every KPI,
evidence verified through OpenAlex · ORCID · Crossref, Thai fiscal year (ต.ค.–ก.ย.) and
พ.ศ. dates native. See `context/provenance.md` for the file-by-file extraction map.

## When to use

Use this skill whenever generating or editing UI for Research Data System: KPI dashboards,
target-vs-actual tables, evidence registers, faculty comparisons, funding trackers, or any
surface that speaks to university governance. Do not use it for unrelated consumer or
marketing surfaces.

## How to use

1. Copy the `:root` block from `colors_and_type.css` (or link the file) before any layout CSS.
2. Load fonts exactly as the source: Inter + Noto Sans Thai, weights 400–700, `display=swap`.
3. Set `lang="th"` when copy is Thai; body `font-size:15px; line-height:1.55`.
4. Put `.num` (`font-variant-numeric:tabular-nums`) on every data value, date, and percentage.
5. Copy component classes from `ui_kits/app/kit.css` — `.btn`, `.btn-ghost`, `.kpi-card`,
   `.chip ok/behind/src`, `.bar`/`.mini-bar`, `.fbar` with pace tick, `.panel`, `.stat`,
   `.filter-btn`, `.fy-switch`, `.topbar`, `.rank`, `dialog` styling — instead of writing
   CSS from scratch. Match the structure of the four preserved reference screens before
   inventing new layout.

## Design-System Highlights

- **Palette lock** — only `#ffffff #f7f8fa #111111 #6b7280 #d9dee7 #0b6b3a`. Derive soft/hover
  states with `color-mix(in oklch, …)` exactly as in `colors_and_type.css`. Never introduce new hexes.
- **Green is signal** — `#0b6b3a` appears on: met/exceeded status, primary buttons, the actual
  data series, active-nav underline, brand mark, links. Never as a background wash.
- **Below target is ink, not red** — encode `<100%` with `--fg` fills/text and the neutral
  `.behind` chip (observed: K6 75.0% in `kpi-dashboard.html`). No red or orange exists here.
- **On/selected state is solid `--fg`** with white text (FY switch, filter pills) — not green.
- **Shape** — radius 8px on cards/panels/buttons/dialogs; 999px on chips, pills, and bar
  tracks/fills; 1px `--border` hairlines; thicker only for the 2px active-nav underline
  and the pace tick.
- **Tables first** — uppercase 11px muted headers, right-aligned tabular numerals, hover
  `--surface` rows, sticky first column + edge shadow on wide matrices, `aria-sort` on sort.
- **Charts** — hairline dashed gridlines, dashed `--border` target line, solid 2.5px accent
  actual line with 3px dots, direct end-label. Fills, never bare outlines; no gradients.
- **Motion** — 150ms color/background transitions only; 50ms `translateY(1px)` press;
  `:focus-visible` 2px accent outline; honor `prefers-reduced-motion`.
- **Voice** — formal Thai for the President and council; status wording is
  เกินเป้าหมาย / ต่ำกว่าเป้าหมาย; footers cite OpenAlex · ORCID · Crossref and the
  last-updated date. Never: world-class, cutting-edge, impactful, synergy, leading-edge.
- **Honesty** — no invented metrics; missing data gets an honest labelled placeholder.
