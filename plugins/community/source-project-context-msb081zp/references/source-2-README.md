# Research Data System — Design System Package

Institutional, evidence-led dashboard system for Thai university research-performance
reporting (MHESI อว. KPIs, target vs actual, evidence attached). Extracted from the
working prototype in source project `7f965e01-731b-44fa-aeb9-261cce715d4e`
("New Research Data System Design").

## Product Overview

Research Data System (ระบบฐานข้อมูลงานวิจัยกลางของมหาวิทยาลัย) is a governance
product: the university's central research-performance registry and reporting
application. The product provides target-vs-actual tracking on every MHESI (อว.) KPI
for the President and university council, and includes verified evidence registers —
publications confirmed through OpenAlex, ORCID, and Crossref and claimed by their
authors. The platform features external-funding totals counted at the data level from
the central budget system (never estimated), and it is designed for Thai fiscal year
(ต.ค.–ก.ย.) reporting with พ.ศ. dates native to every screen. This workspace supports
reviewers and future agents who build new surfaces for the product.

Primary surfaces (preserved as evidence at the project root):

- `index.html` — launcher with screen cards and fiscal-year metadata.
- `kpi-dashboard.html` — six KPI cards, cumulative trend chart, faculty summary, status table.
- `kpi-detail.html` — KPI drill-down with stat blocks, pace bars, and a verified evidence register.
- `kpi-faculty.html` — sortable 6 KPI × 6 faculty success matrix and ranked drill table.

## Start here

1. **`DESIGN.md`** — the system: product context, color, type, spacing, layout, components, motion, voice, anti-patterns.
2. **`preview/index.html`** — review launcher linking the focused preview cards below.
3. **`ui_kits/app/index.html`** — applied kit: a working mini-dashboard assembled from the shared component stylesheet.
4. **`SKILL.md`** — invocation-ready skill for generating new UI under this system.

## Preview manifest

| Card | What reviewers should check |
| --- | --- |
| `preview/colors-primary.html` | Registered 6-color palette, derived oklch states, binary status encoding |
| `preview/typography-specimens.html` | Inter + Noto Sans Thai scale, tabular numerals, eyebrow/table-header styles |
| `preview/spacing-tokens.html` | 8px baseline scale, panel/card padding, 16px grid gaps, shell rhythm |
| `preview/radius-shadows.html` | 8px/pill radii, ink-derived shadows, 1px hairlines |
| `preview/components-buttons.html` | Live buttons, chips, KPI cards, stats, table, dialog (rendered from kit.css) |
| `preview/brand-assets.html` | Preserved brand-mark SVG usage and brand voice do/don't |
| `preview/applied-surfaces.html` | Live iframes of all four preserved source screens |

## Package contents

```
DESIGN.md                 System documentation (authoritative)
SKILL.md                  How to apply this system when generating new UI
README.md                 This file
colors_and_type.css       Token + base-type layer (verbatim from source :root)
index.html                Preserved source launcher (evidence, unmodified)
kpi-dashboard.html        Preserved source screen — KPI overview
kpi-detail.html           Preserved source screen — KPI drill-down
kpi-faculty.html          Preserved source screen — faculty comparison
assets/
  brand-mark.svg          Vectorized "R" brand mark from the source topbar
  README.md               Asset notes (incl. what intentionally does not exist)
context/
  source-context.md       Handoff note from project creation
  provenance.md           Evidence map: what was extracted from which file
preview/                  Focused review cards (manifest above)
ui_kits/app/
  README.md               Kit docs: structure, workflow, design notes, source basis
  kit.css                 Shared component stylesheet (bound to tokens)
  index.html              Applied mini-dashboard built from kit.css
  components/
    nav-shell.html        Topbar / navigation component page
    kpi-card.html         KPI card + stat blocks component page
    data-table.html       Tables, sortable matrix, chips, bars component page
    controls.html         Buttons, FY switch, filter pills, dialog component page
```

No `fonts/` or `build/` artifacts exist: the source loads Inter + Noto Sans Thai from
Google Fonts and uses no raster icons or imagery — that absence is documented, not a gap
to fill. The one preserved brand asset is `assets/brand-mark.svg`, vectorized from the
source topbar's CSS definition. See `context/provenance.md` § Gaps.

## Review Workflow

1. Read `DESIGN.md` §1 (product context) and §10 (anti-patterns) first.
2. Open `preview/index.html` and walk the cards top-to-bottom; each card names the source
   file its evidence came from.
3. For implementation, link `colors_and_type.css` then `ui_kits/app/kit.css`, load fonts as
   shown below, and copy classes from the kit pages — never write component CSS from scratch.
4. Verify against the preserved source screens (`applied-surfaces.html` embeds them) before
   shipping a new surface.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+Thai:wght@400;500;600;700&display=swap" rel="stylesheet">
```

Rules that matter: only the six registered palette hexes; University Green `#0b6b3a`
is signal-only (met/exceeded, primary actions, actual series); below-target is
near-black `#111111`, never red; numbers are always tabular; Thai fiscal year and
พ.ศ. dates are native.
