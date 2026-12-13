# Dark mode color tests: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- **FR-001:**
  - `playwright.config.ts` has no projects, and stores `mordoc-theme: light` in local storage before each page loads.
  - `test/e2e/helpers.ts` has no `projectTheme`, and `openPage` checks the light theme.
  - `test/e2e/components.spec.ts` has no `byTheme`, and checks only the light mode colors.
  - `test/e2e/api-reference.spec.ts` has no `test.skip` for the dark theme.
- **FR-002:**
  - `test/e2e/helpers.ts` has `openPageInTheme`, which stores the theme in local storage before the page loads, and `textBackgrounds`, which gives the background color of each visible text on the page, or none for a text over a background image.
  - `test/e2e/dark-mode.spec.ts` compares the background of each text in light and dark mode on each page in the site's `sitemap.xml`, in the search with results and in the mobile menu, and lists the texts whose background is the same, apart from the two in FR-002.

## Decisions
- **D-001:** Compare the background of each text in light and dark mode, because a fixed background is the usual dark mode bug, and the comparison needs no list of expected colors. Rejected: comparing the text color too, which fails for accent text that stays the same on purpose; checking contrast, parked as `test-text-contrast`; and checking the CSS for fixed colors, which belongs with `fix-component-colors-follow-theme`.
- **D-002:** Set the theme in `dark-mode.spec.ts` itself, because only that file needs both themes. Rejected: a `dark` project that runs only that file.
