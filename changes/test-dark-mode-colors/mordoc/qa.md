# Dark mode color tests: QA Plan

**Change:** `test-dark-mode-colors`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Browser tests only; the build tests don't change.
- Run `npm run check` and `npm run test:e2e`.

## Test Coverage
- **AC-001:** `npm run test:e2e` lists each existing test once, without a theme in its name, and all pass. The run takes less time than on main.
- **AC-002:** `dark-mode.spec.ts` passes. Giving the callout a fixed light background and dark text in its CSS, by hand, makes it fail with the page and the callout's text; the change is undone afterwards.
