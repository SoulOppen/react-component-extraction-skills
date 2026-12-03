---
name: main-layout
description: "Trigger: layout principal, main layout, page shell, header layout, footer principal. Force every page into one of two layouts: page + main footer, or header + page + main footer."
license: Apache-2.0
metadata:
  author: "ariel"
  version: "1.0"
---

## Activation Contract

Apply when creating or editing any React/TSX page, page shell, or layout in this project. Every page MUST render inside one of the two principal layouts:

1. `MainLayout` — page slot + principal footer, no header. Used by pages without navigation.
2. `HeaderLayout` — header/nav + page slot + principal footer. Used by pages with navigation.

Canonical files: `resources/js/layouts/main-layout.tsx`, `resources/js/layouts/header-layout.tsx`, and a shared `resources/js/components/main-footer.tsx`.

## Hard Rules

- Every page renders inside exactly one principal layout; never render a bare page.
- `MainLayout` provides exactly two regions: `<main className="flex-1">{children}</main>` (page slot) and `<MainFooter />`, plus an optional `header` slot that only `HeaderLayout` uses.
- `HeaderLayout` adds the header/nav and composes `MainLayout`; it must not duplicate the page slot or the footer.
- `MainFooter` is defined once and rendered only from `MainLayout`; pages never render their own footer.
- Pages without navigation (login, register, password reset, error, legal) use `MainLayout`.
- Pages with navigation (catalog, detail, dashboard, bookings) use `HeaderLayout`.
- Choose the layout at the page root; never nest `HeaderLayout` inside `MainLayout` or the reverse.
- Keep the footer at the bottom: `min-h-screen flex flex-col` on the root and `flex-1` on the page slot.
- Mobile-first; use `brand-*` tokens and `font-display` per `react-brand-guidelines`.

## Decision Gates

| Situation | Action |
|---|---|
| New page without nav | Wrap in `MainLayout` (page + footer) |
| New page with nav/header | Wrap in `HeaderLayout` (header + page + footer) |
| Auth pages (login, register, reset) | `MainLayout`, no header |
| Page renders its own `<footer>` | Delete it; use `MainFooter` via `MainLayout` |
| Page renders its own top header | Let `HeaderLayout` own it, or keep a page-specific sub-header inside the slot |
| Page already inside a principal layout | Fix the composition; do not wrap again |
| Only page + footer needed | `MainLayout` |

## Execution Steps

1. Locate or create `resources/js/layouts/main-layout.tsx`, `resources/js/layouts/header-layout.tsx`, and `resources/js/components/main-footer.tsx`.
2. Wrap the page root in the correct layout for its navigation needs.
3. Move any page-level footer into `MainFooter` and remove duplicates.
4. Make `HeaderLayout` render its header plus `<MainLayout>{children}</MainLayout>`.
5. Run format, lint, typecheck, build, and the relevant tests.

## Output Contract

Return the layout and footer files touched, the layout chosen per page and why, duplicated footers/headers removed, and checks run.

## References

- [react-page-structure-component](../react-page-structure-component/SKILL.md)
- Project skill `react-brand-guidelines` (`skills/react-brand-guidelines/SKILL.md`) for palette and typography tokens.
