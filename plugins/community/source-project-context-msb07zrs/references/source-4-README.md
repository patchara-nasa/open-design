# ui_kits/app — Research Data System applied interface kit

A working interface kit assembled from `kit.css`, the component layer extracted
class-for-class from the four preserved source screens at the project root
(`index.html`, `kpi-dashboard.html`, `kpi-detail.html`, `kpi-faculty.html` —
see `context/provenance.md` for the extraction map). This is not a generic
static mock: `index.html` is a functioning mini-dashboard with a working fiscal-year
toggle rendering the source prototype's real sample data.

## Structure

| File | Contents | Source basis |
| --- | --- | --- |
| `kit.css` | Shared component stylesheet — shell, buttons, switches, chips, KPI card, stats, panels, bars, tables, rank, legend, dialog, responsive + reduced-motion | All four source screens |
| `index.html` | Applied App shell: topbar, FY switch, KPI grid, pace bars, faculty rows, status table | `kpi-dashboard.html` + `kpi-detail.html` |
| `components/nav-shell.html` | Topbar + nav states, brand lockup (CSS mark and preserved SVG), breadcrumb, footer sourcing note | All four source screens |
| `components/kpi-card.html` | KPI card anatomy (met vs below-target), stat row, pace bars | `kpi-dashboard.html`, `kpi-detail.html` |
| `components/data-table.html` | Status table, working sortable sticky-column matrix, rank badges, mini bars | `kpi-dashboard.html`, `kpi-faculty.html` |
| `components/controls.html` | Buttons, working FY switch and filter pills, progress bars, evidence dialog | `kpi-dashboard.html`, `kpi-detail.html` |

Component vocabulary note (honest scope): this system has an App shell, KPI cards,
panels, and tables — and intentionally no Sidebar, Composer, InputBar, ChatArea, or
MessageBubble patterns. Navigation is a flat visible topbar and input happens through
FY switches, filter pills, and native dialogs (see `DESIGN.md` §10 anti-patterns). Do
not introduce those patterns when extending the kit.

## Usage

1. Link stylesheets in this order: `colors_and_type.css` → `kit.css` → page styles
   (component pages under `components/` already use the correct relative paths).
2. Load fonts exactly as the source: Inter + Noto Sans Thai 400–700 with `display=swap`.
3. Copy and compose markup from the kit page closest to your surface; reuse the same
   class names rather than writing new CSS.
4. Keep interactions functional (FY switch, sort, filters, dialog) — every demo in this
   kit works, and new surfaces you build from it should too.

## Design Notes

- Source-backed tokens only: the six registered palette values (see `DESIGN.md` §3).
  Green is signal-only; below-target is ink `#111111`, never red.
- Radius 8px or pill; 1px `--border` hairlines; 2px only for the active-nav underline
  and the pace tick.
- Typography is Inter + Noto Sans Thai; `.num` (tabular-nums) on every data value,
  date, and percentage.
- On/selected control state = solid `--fg` with white text (never green).
- Fiscal year พ.ศ. with the ต.ค.–ก.ย. range spelled out; footers cite
  OpenAlex · ORCID · Crossref plus a last-updated date.
- `:focus-visible` 2px accent outline on all interactive elements; honor
  `prefers-reduced-motion` (both already wired in `kit.css`).
