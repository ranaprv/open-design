# Landing Page Finops Audit Tool — Design System

A complete design system for a cloud FinOps (Financial Operations) audit platform. This system powers landing pages, product dashboards, and embedded widgets for cloud cost management and savings optimization.

## Design System ID

`user:landing-page-finops-audit-tool-design-system`

## Product overview

**CloudOpt** (placeholder product name) is a FinOps audit tool that helps organizations reduce cloud infrastructure costs across AWS, Azure, GCP, and OCI. The platform provides automated cost discovery, savings recommendations, commitment management, budget tracking, and executive reporting.

**Primary surfaces:**
- **Landing page** (marketing) — hero, features, testimonials, pricing, FAQ
- **App dashboard** — KPI overview, cost trends, savings recommendations
- **Recommendations list** — filterable, sortable savings opportunities
- **Cost explorer** — multi-dimensional spend analysis with breakdowns
- **Settings & account** — profile, notifications, cloud account connections

**Core audience:** FinOps Leads, Cloud Architects, CTOs, CFOs, Engineering Teams, MSPs, GCCs

## Source context

Generated from Open Design project `2c9a98ae-d1e7-4537-a8c3-61a6ab878c47` (Landing Page Finops Audit Tool). The source project contained no pre-existing files. All design tokens, components, and patterns were inferred from the user's stored profile and FinOps industry conventions. See `context/provenance.md` for full generation notes.

## Package contents

```
.
├── DESIGN.md                  # Full design system documentation (9 sections + source context)
├── SKILL.md                   # Agent skill definition (YAML frontmatter, reuse sections)
├── README.md                  # This file — package guide + preview manifest
├── colors_and_type.css        # Token definitions + component classes (700+ lines)
├── context/
│   ├── source-context.md      # Source project provenance
│   └── provenance.md          # Detailed generation notes & decisions
├── assets/
│   └── placeholder.txt        # Asset directory manifest (no source assets provided)
├── preview/                   # Visual preview cards (7 focused HTML files)
│   ├── index.html             # Preview hub (card-based navigation)
│   ├── colors.html            # Full colour palette with hex + OKLch swatches
│   ├── typography.html        # Complete type scale with font family demos
│   ├── spacing.html           # Spacing scale, border radius, shadow levels
│   ├── components.html        # Interactive component gallery (buttons, cards, forms, tables, etc.)
│   ├── brand.html             # Brand assets status & wordmark preview
│   └── ui-surfaces.html       # Applied UI surfaces overview
└── ui_kits/
    └── app/
        ├── README.md           # App UI kit documentation & reuse guide
        ├── index.html          # Full interactive landing page
        ├── dashboard.html      # App dashboard with KPI row + charts + recommendations
        ├── recommendations.html# Filterable, sortable recommendations table
        ├── cost-explorer.html  # Cost explorer with spend trend + breakdown
        └── settings.html       # Account settings with profile, notifications, billing
```

## Quick start

```html
<link rel="stylesheet" href="colors_and_type.css">
```

Import `colors_and_type.css` as the first stylesheet in any artifact. It binds all design tokens to `:root` and provides a complete component class library.

## Preview manifest

Reviewers should start with these preview cards:

| Preview | What to inspect |
|---------|----------------|
| `preview/index.html` | Preview hub — navigate all cards |
| `preview/colors.html` | Brand palette, semantic colours, surface tokens, text hierarchy |
| `preview/typography.html` | Type scale (Display XL → Caption), font family comparisons |
| `preview/spacing.html` | Spacing scale bars, border radius samples, shadow demos |
| `preview/components.html` | Button variants, cards, metric tiles, badges, forms, tabs, data tables, accordions, toasts, empty states |
| `preview/brand.html` | Wordmark lockup, logo placeholders, cloud provider badges |
| `preview/ui-surfaces.html` | Applied surfaces: landing hero, app dashboard, recommendations list |

Applied UI kit screens:

| Screen | File | What it demonstrates |
|--------|------|---------------------|
| Landing page | `ui_kits/app/index.html` | Full marketing page with 10 sections |
| App dashboard | `ui_kits/app/dashboard.html` | KPI metrics, bar & donut charts, recommendations table |
| Recommendations | `ui_kits/app/recommendations.html` | Filterable data table, summary cards, tabs |
| Cost explorer | `ui_kits/app/cost-explorer.html` | Date range controls, spend trend, breakdown, cost table |
| Settings | `ui_kits/app/settings.html` | Form controls, toggles, cloud account status, danger zone |

## Reuse workflow

This package is designed to be consumed by both human designers and agent systems. Follow the workflow for your role:

### For agents (Claude/skills)

1. **Discover**: Read `SKILL.md` (YAML frontmatter makes this discoverable). The `user-invocable: true` flag tells the agent system this skill can be invoked.
2. **Learn**: Read `DESIGN.md` in full — it documents all 9 design system sections with source context.
3. **Token bind**: Import or copy `colors_and_type.css` into artifact files. All tokens are CSS custom properties on `:root`.
4. **Build**: Use component classes (`.btn`, `.card`, `.data-table`, etc.) from `colors_and_type.css`. Reference layout contracts in DESIGN.md §5.
5. **Preview**: Open `preview/index.html` to visually verify colour, typography, spacing, and components before generating artifacts.
6. **Extend**: Add new component classes to `colors_and_type.css`, document in `DESIGN.md`, add preview card in `preview/`.

### For designers

1. **Browse**: Open `preview/index.html` to navigate all design system previews.
2. **Inspect colours**: `preview/colors.html` — hex + OKLch for every token.
3. **Inspect typography**: `preview/typography.html` — full type scale with font family demos.
4. **Inspect spacing**: `preview/spacing.html` — scale bars, radius, shadows.
5. **Inspect components**: `preview/components.html` — interactive gallery with all variants.
6. **See applied**: `ui_kits/app/*.html` — real product surfaces using the system.
7. **Review brand**: `preview/brand.html` — logo/wordmark status, cloud provider badges.

### For developers

1. **Token library**: `colors_and_type.css` is a self-contained CSS custom properties file. Import it into any project.
2. **Component classes**: All UI elements are class-driven. No JavaScript framework dependency.
3. **Responsive**: Breakpoints at 768px, 1024px for sidebar collapse and grid reflow.
4. **Dark-first**: System is dark mode by default. All colours meet WCAG AA contrast on `--bg-surface`.
5. **Integration**: Copy `colors_and_type.css` directly. For production, extract the `:root` tokens and component classes into your build pipeline.

### Source evidence references

| Reference | Location |
|-----------|----------|
| Provenance & generation notes | `context/provenance.md` |
| Original source context | `context/source-context.md` |
| Asset manifest (placeholders) | `assets/placeholder.txt` |
| Design system SKILL | `SKILL.md` |
| Full design documentation | `DESIGN.md` |

## Visual identity (quick reference)

- **Canvas**: Deep navy slate — `#080c18`
- **Accent**: Electric cyan — `#0fb5d6`
- **Savings**: Green — `#10b981`
- **Warning**: Amber — `#f59e0b`
- **Overspend**: Red — `#ef4444`
- **Display type**: Plus Jakarta Sans (700–800)
- **Body type**: Inter (400–600)
- **Data**: JetBrains Mono (400–600, tabular-nums)

## File architecture

| File | Purpose |
|------|---------|
| `DESIGN.md` | Full design system reference for humans and agents |
| `colors_and_type.css` | Machine-readable token definitions + component CSS |
| `SKILL.md` | Agent skill contract with YAML frontmatter |
| `preview/*.html` | Visual preview cards for reviewing the design system |
| `ui_kits/app/*.html` | Applied app UI kit showing real product screens |
| `context/provenance.md` | Generation notes and design decision rationales |

## Changelog

| Version | Date | Notes |
|---------|------|-------|
| 1.0.0 | 2025-07-15 | Initial release — design system generated from FinOps audit tool project |
