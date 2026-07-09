---
name: landing-page-finops-audit-tool
description: Design system skill for building FinOps audit tool artifacts — landing pages, app dashboards, and embedded widgets for cloud cost management and savings optimization.
user-invocable: true
---

# FinOps Audit Tool — Design System Skill

> Skill ID: `skill:landing-page-finops-audit-tool`
> Surface: web
> Design System: `user:landing-page-finops-audit-tool-design-system`

## What is inside

This skill encodes the complete visual language, component library, layout patterns, and operational constraints for a cloud FinOps audit platform. It enables agents to generate production-quality artifacts using the Landing Page Finops Audit Tool Design System.

## Source context

The design system was created from Open Design project "Landing Page Finops Audit Tool" (2c9a98ae-d1e7-4537-a8c3-61a6ab878c47). The source project had no pre-existing files — all design tokens, components, and layout rules were inferred from:

- **User profile**: FinOps platform for cloud cost savings targeting FinOps Leads, Cloud Architects, CTOs, CFOs, Engineering Teams, MSPs, GCCs
- **Product domain**: Cloud cost management (AWS Cost Explorer, Azure Cost Management, GCP Cost Management conventions)
- **Industry conventions**: Dark-mode first, green-for-savings semantics, monospace cost data

See `context/provenance.md` for detailed generation notes.

## When to use

Use this skill when the user asks for:
- A FinOps / cloud cost management landing page
- A cloud cost audit or savings analysis dashboard
- A multi-cloud cost comparison tool
- A FinOps platform UI prototype
- A savings recommendation engine interface
- A budget tracking or cost explorer application

## How to use

1. **Read the design system**: Start by reading `DESIGN.md` (full reference) and importing `colors_and_type.css` into artifact files.
2. **Bind tokens**: Copy the `:root` custom properties from `colors_and_type.css` or import via `<link>`.
3. **Use component classes**: All UI components (buttons, cards, forms, tables, badges, modals, etc.) are defined as reusable CSS classes in `colors_and_type.css`.
4. **Reference layout contracts**: See `DESIGN.md` §5 for landing page and app UI structure.
5. **Preview**: Open `preview/index.html` to visually inspect all tokens and components before generating artifacts.

## Design system highlights

| Feature | Token/Value |
|---------|-------------|
| Canvas | `--bg-canvas: #080c18` |
| Accent | `--brand-cyan: #0fb5d6` |
| Savings | `--green-save: #10b981` |
| Warning | `--amber-warn: #f59e0b` |
| Overspend | `--red-overspend: #ef4444` |
| Display font | Plus Jakarta Sans (700–800) |
| Body font | Inter (400–600) |
| Mono font | JetBrains Mono (400–600, tabular-nums) |
| Component classes | `.btn`, `.card`, `.data-table`, `.badge`, `.tabs`, `.accordion`, `.modal`, `.toast`, `.input`, `.select`, `.toggle`, `.sidebar`, `.navbar`, `.metric-card`, `.empty-state` |

## Layout contracts

### Landing page (10 sections)
1. Navbar → 2. Hero → 3. Trust bar → 4. Features → 5. How it works → 6. Testimonials → 7. Pricing → 8. FAQ → 9. Footer

### App UI (sidebar + topbar + content)
- Sidebar: 240px (64px collapsed), icon + label nav items
- Topbar: 64px, breadcrumbs + search + notifications + avatar
- Content: KPI row + chart cards + data table + optional detail drawer

## Skill assets

```
assets/              — Brand asset placeholders (no source assets provided)
references/          — (to be added: layouts.md, checklist.md)
```

## Anti-patterns (enforced by this skill)

- ❌ Warm beige/peach/pink backgrounds — FinOps is cold-tone
- ❌ Same font for display and body — must use different families
- ❌ Purple/violet gradients — signature is cyan + navy
- ❌ Floating designer controls in product UI
- ❌ Invented metrics — use "estimated savings" or grey blocks
- ❌ Card-with-left-border-accent — use surface colour or shadow instead
- ❌ Generic emoji icons (✨ 🚀)
- ❌ Body text under 14px on landing pages
