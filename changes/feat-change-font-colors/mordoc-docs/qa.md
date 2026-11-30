# Change the font sizes and colors: QA Plan

**Change:** `feat-change-font-colors`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- `mordoc-docs` has no automated tests, so the site is checked by hand in the preview, with Mordoc from its `feat-change-font-colors` branch.
- Every page still builds and opens as before.

## Test Coverage
- **AC-005:** On the home page, the hero is `#f5f5f5` in light mode and `#1e1e1e` in dark mode.
- **AC-008:** The site shows Mordoc's default colors: the red accent `#d84315`, the light grey header with the white search field, and the code blocks of FR-004, in light and dark mode.
