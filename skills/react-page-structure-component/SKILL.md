---
name: react-page-structure-component
description: "Trigger: page header, footer, dialog, section, article, aside, definition list, table, form extraction. Use framework colocation paths first, else page-scoped files, unless reused across pages."
license: Apache-2.0
metadata:
  author: SoulOppen
  version: "1.0"
---

## Activation Contract
Apply when creating or editing a React/TSX page that contains inline `<header>`, `<footer>`, Dialog/dialog, `<section>`, `<article>`, `<aside>`, `<dl>`, `<table>`, or `<form>` blocks, or when reviewing such a page.

## Hard Rules
- MUST move every matching page-level block into its own component file before finishing the page.
- Treat `<article>` and `<aside>` as page-level landmarks: extract each into its own component file.
- Extract a `<dl>` (definition list) as one block and keep its `dt`/`dd` pairs inside it; a repeated `div > dt + dd` row is an item, so handle it with `react-repeated-component`, not this skill.
- Do NOT extract a bare `dt` or `dd`: outside its `<dl>` the term/definition relationship is lost.
- Extract a `<table>` as one block and keep `thead`/`tbody`/`th`/`td` inside it, preserving table semantics (`<caption>`, `th scope`); a repeated `tr` row is an item, so handle it with `react-repeated-component`, not this skill.
- Do NOT extract a bare `tr`, `td`, or `th`: outside its `<table>` the row/cell relationship and accessibility are lost.
- A `div` that only applies layout (grid/flex) is a container, not a unit: extract a `div` only when it represents a section or variant with its own identity and content, never because of its `display`.
- Follow the host framework's colocation convention when one exists (e.g., Next.js App Router `app/<route>/_components/`); use the page-scoped folder only as fallback.
- As fallback, place page-only parts in a sibling subfolder named after the page: `pages/welcome/header.tsx`, `pages/auth/register/form.tsx`.
- Move a part to shared `components/` only when the same part is rendered by 2+ pages; repetition inside one page does not count.
- Keep conditions, iteration, state, handlers, and data fetching in the page; pass typed props and callbacks to extracted parts.
- Name files after the part and its intent (`features-section.tsx`, `cancel-booking-dialog.tsx`); use generic `header.tsx`/`footer.tsx`/`form.tsx` when there is only one.
- Do not duplicate markup across parts; reuse the extracted component instead.

## Decision Gates
| Situation | Action |
|---|---|
| Framework defines a colocation path | Use that path; do not invent a new folder |
| Part used by one page only | Extract to framework colocation path, else `pages/<page>/<part>.tsx` |
| Same part used by 2+ pages | Extract to shared `components/` |
| Primitive UI-kit element (Button, Input, Card) | Keep in `components/ui/`; this skill does not apply |
| Several `<section>` blocks | One component per section, intent-named |
| `<article>` or `<aside>` block | Extract one landmark component, intent-named |
| `<dl>` schedule/hours list | Extract the `dl` as one block; keep `dt`/`dd` inside |
| Repeated `div > dt + dd` row | Handle the item with `react-repeated-component` |
| `div` used only for grid/flex layout | Keep as a container; do not extract |
| `div` that is a distinct section/variant | Extract only when it has its own identity and content |
| Bare `dt` / `dd` | Never extract alone; keep inside its `dl` |
| `<table>` block | Extract the table as one block; keep `thead`/`tbody`/`th`/`td` inside |
| Repeated `<tr>` row | Handle the row with `react-repeated-component` |
| Bare `<tr>` / `td` / `th` | Never extract alone; keep inside its `<table>` |
| Reuse count unknown | Search all pages before choosing the folder |

## Execution Steps
1. Locate every header/footer/dialog/section/article/aside/dl/table/form block in the target page.
2. Detect the framework colocation convention, search other pages for the same part, and choose a framework, fallback, or shared path.
3. Create each file, move the markup, export the component, and pass typed props from the page.
4. Update imports; run format, lint, typecheck, and the relevant tests/build.
5. Return the output contract below.

## Output Contract
Return files created/modified with paths; for each part, its target path and framework/fallback/shared reason; any part left inline with the exact reuse reason; checks run.

## References
- [react-conditional-component](../react-conditional-component/SKILL.md)
- [react-repeated-component](../react-repeated-component/SKILL.md)
