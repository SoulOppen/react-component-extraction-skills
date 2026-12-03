# React Component Extraction Skills

Complementary agent skills that enforce React component extraction patterns so UI code stays clear, reusable, and easy to review.

These skills target four common cases that should not stay inlined:
- **Conditional UI**: when a branch renders only under a condition (states, variants, or gated sections), extract it into its own component file.
- **Repeated UI**: when the same UI structure renders multiple times (lists, maps, grids, rows, or cards), extract the item into its own component file.
- **Page structure**: page-level `header`, `footer`, `dialog`, `section`, `article`, `aside`, `dl`, `table`, and `form` blocks follow the framework's colocation convention, or a page-scoped subfolder as fallback, unless the same part is reused by several pages.
- **Main layout**: every page renders inside one principal layout, either `MainLayout` (page + shared footer) or `HeaderLayout` (header + page + footer), never a bare page or a duplicated footer.

## Skills

| Skill | Purpose | Typical triggers |
| --- | --- | --- |
| `react-conditional-component` | Extract conditionally rendered UI branches into separate component files (one meaningful branch/state per component). | `condition ? A : B`, `condition && <...>`, loading/error/empty/success states, permission/feature-flag gated UI |
| `react-repeated-component` | Extract repeated per-item UI into separate component files while keeping iteration and keys in the parent. | `.map()` / `.flatMap()` JSX, cards/lists/rows/options rendered per item, duplicated item markup |
| `react-page-structure-component` | Extract `header`, `footer`, `dialog`, `section`, `article`, `aside`, `dl`, `table`, and `form` into page-scoped component files; share only when 2+ pages use the same part. | page header/footer, dialogs, sections, forms, page-scoped component folder |
| `main-layout` | Force every page into one of two principal layouts: `MainLayout` (page + shared footer) or `HeaderLayout` (header + page + footer). | layout principal, main layout, page shell, footer principal, header layout |

## Installation

Install with the [skills CLI](https://github.com/vercel-labs/skills) (`npx skills`):

```bash
# Install all skills (project scope by default)
npx skills add SoulOppen/react-component-extraction-skills

# Install a single skill
npx skills add SoulOppen/react-component-extraction-skills@react-conditional-component
npx skills add SoulOppen/react-component-extraction-skills@react-repeated-component
npx skills add SoulOppen/react-component-extraction-skills@react-page-structure-component
npx skills add SoulOppen/react-component-extraction-skills@main-layout
```

- Add `-g` to install globally, or `-y` to skip prompts.
- Run from the project where you want the skills available.
- See `npx skills --help` for agent and scope options.

## When to use

- A render branch is a distinct UI block (multi-element, has handlers/hooks, maps data, or represents a named state/variant) → extract it (`react-conditional-component`).
- A `.map()` (or similar) returns meaningful per-item UI → extract the item component and keep the `key` on the mapped element in the parent (`react-repeated-component`).
- Keep trivial, same-structure micro-toggles (text/class/attribute only) inline when extraction adds no clarity.
- Extract page-level structural blocks into the framework's colocation path when one exists, else a page-scoped subfolder; promote a part to shared `components/` only when 2+ pages render it (`react-page-structure-component`).
- Every page renders inside one principal layout: `MainLayout` (page + shared footer) for pages without navigation, `HeaderLayout` (header + page + footer) for pages with it; never a bare page and never a duplicated footer (`main-layout`).

The extraction skills are complementary: conditional list states (loading/empty/error/content) use `react-conditional-component`, and the rendered items use `react-repeated-component`. Page structure is handled by `react-page-structure-component`, and the page shell by `main-layout`.

## Repository structure

```text
skills/
├── main-layout/
│   └── SKILL.md
├── react-conditional-component/
│   └── SKILL.md
├── react-page-structure-component/
│   └── SKILL.md
└── react-repeated-component/
    └── SKILL.md
```

Each `SKILL.md` defines activation triggers, hard rules, decision gates, execution steps, and an output contract.

## Use as a Git submodule

To keep these skills versioned and updatable inside another repository:

```bash
# Add as a submodule (choose any path you prefer)
git submodule add https://github.com/SoulOppen/react-component-extraction-skills.git skills/external/react-component-extraction-skills

# Update to the latest version later
git submodule update --remote --merge skills/external/react-component-extraction-skills
```

Commit the `.gitmodules` entry and the submodule pointer in the consuming repository after adding or updating.

## Compatibility

- Designed for React/TSX codebases (including React + TypeScript stacks such as Inertia + component libraries).
- Distributed in the standard agent-skills format (`skills/<name>/SKILL.md`) compatible with `npx skills add`.

## License

Apache-2.0. See [LICENSE](LICENSE).
