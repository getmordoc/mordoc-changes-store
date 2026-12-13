# Search window reopens after Enter opens a result: QA Plan

**Change:** `fix-search-enter-reopens`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Functional browser tests only, in a new group "opening a search result" in `test/e2e/search.spec.ts`, on the components example site that `playwright.config.ts` builds and serves, in the `light` and `dark` projects. The search needs the Pagefind index that only a build makes, so no unit test can reach it.
- Each test opens the search window by clicking the header's search button, as in the steps to reproduce, so the button has focus when the window closes.
- Must not regress: picking a result with the mouse, and the existing browser tests in `search.spec.ts`, `components.spec.ts`, `api-reference.spec.ts` and `accessibility.spec.ts`.
- Commands: `npm run check`, `npm run test:build` and `npm run test:e2e` (which builds first), or `npm test` for all three.

## Test Coverage
- **AC-001:** Open the home page, click the header's search button, type `marina`, wait for the results and press Enter. Expect the URL to be the first result's link, `/guide/search-titles#search-titles-in-sections`, and no open search window. This test follows the steps to reproduce and fails without the fix.
- **AC-002:** Open the search window as above, type `marina`, and click the first result. Expect the URL to be its link, and no open search window.
- **AC-003:** Open the search window as above, type a query that matches nothing, wait for the "no results" message and press Enter. Expect the search window to stay open, the URL to stay the home page, and the search field to keep the query and focus.
