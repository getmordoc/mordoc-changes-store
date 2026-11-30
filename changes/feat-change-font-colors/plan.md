# Change the font sizes and colors: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc` and `mordoc-docs`.
- In `mordoc`, the colors are the values of the existing settings in the CSS files under `src/app/`, in `:root` for light mode and in `.dark` or `:global(.dark)` for dark mode.
- **FR-001:**
  - `src/app/components/Typography.module.css` gives `.title` 34px, and the `h2` to `h6` in `.prose` 26px, 22px, 19px, 17px and 16px.
- **FR-002:**
  - `src/app/index.css` has `--color-border` `#e0e0e0`, `--color-fg` `#1e1e1e`, `--color-bg-hover` `#f5f5f5` and `--accent` `#d84315`, and in dark mode `--color-surface` `#121212` and `--color-content-fg` `#e0e0e0`.
  - `Callout.module.css`, `Diagram.module.css`, `LanguagePicker.module.css`, `SearchBar.module.css`, `ThemeToggle.module.css`, `Endpoint.module.css` and `FieldTree.module.css` have the Material Design color for each of their colors that is within a barely visible difference of one.
- **FR-003:**
  - `src/app/layout/sidenav/Sidenav.module.css` has `--sidenav-font-weight` 400, and the Material Design colors for `--sidenav-fg`, `--sidenav-fg-muted` and `--sidenav-hover-bg`.
  - `Sidenav.module.css` has `--sidenav-group-label-fg` as `--sidenav-fg` at 70%, so the category titles follow the color of the pages in both modes, and the divider above the top navigation in the mobile menu has `--color-border`.
  - `Sidenav.module.css` has a rule that gives a top-level page link 24px padding on the left when the top-level list has a category next to it.
- **FR-004:**
  - `src/app/components/code-block/CodeBlock.module.css` has `--cb-bg` `#f5f5f5` and the new setting `--cb-code-bg` `#fafafa`, and in dark mode `#121212` and `#1e1e1e`.
  - The code of a code block, with or without a language, has `--cb-code-bg` as its background, a size of `0.8125rem` and a line height of `1.46`.
  - `CodeBlock.module.css` has the new setting `--cb-hover-bg`, `rgba(0, 0, 0, 0.06)` and in dark mode `rgba(255, 255, 255, 0.08)`, as the background of the copy button on hover.
- **FR-005:**
  - `src/app/App.module.css` has `--header-area-bg` `#fafafa`.
  - `SearchBar.module.css` has `--search-bar-bg` `#ffffff`.
- **FR-006:**
  - `src/app/components/hero/Hero.module.css` has `--hero-bg` `#f5f5f5` and `--hero-desc-color` `#616161`, and in dark mode `--hero-bg` `#1e1e1e` and `--hero-desc-color` `var(--color-fg-muted)`.
- **FR-007:**
  - `src/app/pages/skeleton/Skeleton.module.css` has the new settings `--skeleton-bg` `#eeeeee` and `--skeleton-highlight` `#fafafa`, and in dark mode `#2e2e2e` and `#383838`.
  - The bars of the loading placeholder have `--skeleton-bg`, and the moving band `--skeleton-highlight`.
- **FR-009:**
  - `mordoc-docs` has no `config/styles/hero.css` and no `config/theme.css`.
- **FR-010:**
  - `src/app/index.css` has `--font-mono` `"Menlo", "Consolas", monospace`.
  - The search shortcut in `SearchBar.module.css` uses `--font-mono`.

## Decisions
- **D-001:** Colors change through the values of the existing settings, because a site owner already knows those settings. A new setting or rule is added only where none exists: `--cb-code-bg`, `--cb-hover-bg`, `--skeleton-bg`, `--skeleton-highlight`, and the rule for a top-level page in the side navigation. Rejected: new settings for every changed part, as on the `feat-modern-look-and-feel` branch.
- **D-002:** The loading placeholder has the settings `--skeleton-bg` and `--skeleton-highlight`, because no general color is a light grey in both modes: `--color-bg-hover` is bluish in dark mode. Rejected: the general colors, and the hover color of the side navigation, which would tie the placeholder to the side navigation.
- **D-003:** The side navigation finds a category by its group button in CSS, because then `Sidenav.tsx` stays as it is. Rejected: a `category` class set in `Sidenav.tsx`.
- **D-004:** The example site `examples/components` keeps its own hero color, because it shows that a site owner's color wins over Mordoc's. Rejected: removing it, which leaves AC-007 without an example.
- **D-005:** The heading sizes stay fixed values in the CSS, as today. Rejected: new settings for the heading sizes.
- **D-006:** The code font is a list of fonts that come with each system, because Mordoc ships no fonts from other companies. Rejected: `ui-monospace` first, which Chrome doesn't know, so it shows Courier on macOS; and a bundled code font.
