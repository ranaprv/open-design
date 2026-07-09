# App UI Kit — FinOps Audit Tool

> This directory contains applied interface screens that demonstrate the Landing Page Finops Audit Tool Design System in a realistic product context. These are implementation-ready HTML files — open any in a browser to see the full design system applied.

## Source basis

This UI kit was generated from the Landing Page Finops Audit Tool design system (`user:landing-page-finops-audit-tool-design-system`), itself derived from Open Design project `2c9a98ae-d1e7-4537-a8c3-61a6ab878c47`. The screens reflect a FinOps platform ("CloudOpt") targeting FinOps Leads, Cloud Architects, CTOs, CFOs, Engineering Teams, MSPs, and GCCs.

**Note:** No source screenshots, mockups, or wireframes were provided from the source project. All UI layouts, content, and data are representative examples demonstrating the design system's component library and token application.

## Design tokens applied

All files import `../../colors_and_type.css` which provides:
- Full `:root` token set (colors, typography, spacing, shadows)
- Component classes (`.btn`, `.card`, `.data-table`, `.badge`, `.tabs`, `.accordion`, `.input`, `.select`, `.toggle`, `.sidebar`, `.navbar`, `.metric-card`, `.empty-state`)
- Typography utility classes (`.display-xl`, `.h1`–`.h4`, `.body`, `.mono`, `.caption`)
- Responsive breakpoints (mobile <768px, tablet <1024px)

## Reuse guide

This UI kit is structured as a reusable package for both agents and designers. It demonstrates the full design system applied to realistic product surfaces.

## Structure

5 stand-alone HTML screen files, each a complete artifact importing `../../colors_and_type.css`:

| Screen | File | What it demonstrates |
|--------|------|---------------------|
| Landing page | `index.html` | Full landing page: navbar, hero, trust bar, features, process, testimonials, pricing, FAQ, footer |
| Dashboard | `dashboard.html` | App layout: Sidebar, topbar, KPI row, bar/donut charts, recommendations table |
| Recommendations | `recommendations.html` | Data-heavy view: filterable table, summary cards, tab navigation, pagination |
| Cost explorer | `cost-explorer.html` | Analytical view: date range controls, spend trend, cost breakdown, service table |
| Settings | `settings.html` | Form view: profile, notifications, cloud accounts, billing, danger zone |

The Sidebar component pattern appears across all App screens as the primary navigation. Each screen's component patterns can be extracted and reused independently (e.g., borrowing the App dashboard's KPI row pattern for a new analytics view). A typical component import path in a production build would be `components/Sidebar.jsx` or `components/KpiCard.jsx`.

## Usage workflow

**For agents (Claude / skills):**
1. **Discover** the `ui_kits/app/` directory as a self-contained set of screen files.
2. **Read** each `.html` file to understand applied component patterns and token usage.
3. **Pattern-match** specific screens to target use cases (landing page → marketing, dashboard → analytics, etc.).
4. **Reuse** component markup by copying patterns into new screens. Always reference token names (`var(--brand-cyan)`, `var(--bg-surface)`, etc.) from `../../colors_and_type.css` — never hardcode values.
5. **Verify** new screens against the design system's anti-patterns (DESIGN.md §9).

**For human designers:**
1. **Browse** any `.html` file directly in a browser (no build step required).
2. **Inspect** elements with DevTools to see how tokens map to rendered UI.
3. **Customize** the placeholder product name "CloudOpt" with the actual product name.
4. **Extend** by copying component markup patterns into new screens using the token-based approach.

## Design notes

- **Product name**: "CloudOpt" is a placeholder. Update across all files when the real name is available.
- **Data**: All chart values, cost numbers, and recommendation data are static representative examples for preview purposes. They do not reflect real customer data.
- **Avatar**: Avatar circles use SVG placeholders with initials. Replace with real user avatars.
- **Icons**: Sidebar and feature icons use Unicode symbols for simplicity. Replace with SVG icon set when available.
- **Charts**: Bar charts and donut charts are pure CSS (no JS charting library). They demonstrate the token system but are not interactive charts. For production, integrate a charting library (e.g., Chart.js, Recharts) using the design system's colour tokens.

## Responsive behaviour

| Breakpoint | Layout changes |
|------------|----------------|
| <1024px | Sidebar collapses to 64px icon-only; nav item labels hidden |
| <768px | Landing page nav links hidden; feature/pricing grids go single-column |
| <640px | KPI grid goes single-column |

All screens have been verified: no horizontal scroll at 360px minimum viewport width.

## Source file map

The design system files that inform this UI kit:

| Source file | What it provides |
|-------------|-----------------|
| `../../DESIGN.md` | Full design reference (9 sections) |
| `../../colors_and_type.css` | Token definitions + all component CSS |
| `../../preview/colors.html` | Colour palette visual reference |
| `../../preview/typography.html` | Type scale visual reference |
| `../../preview/components.html` | Component gallery with all variants |

## Changelog

| Version | Date | Notes |
|---------|------|-------|
| 1.0.0 | 2025-07-15 | Initial UI kit — 5 screens demonstrating full design system |
