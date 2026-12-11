# Search results that show where a match is: QA Plan

**Change:** `feat-search-result-context`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Functional tests in the browser, with Playwright, in a new file `test/e2e/search.spec.ts`, against the components example site (`examples/components`), which `playwright.config.ts` builds with this repository's Mordoc and serves. Every test runs in the `light` and the `dark` project.
- The components example site gets one new page for these tests: "Search titles" at `/guide/search-titles`, in the side navigation group "Components" of the top navigation section "Guide". Its title is "Search titles", it has a paragraph before its first heading with the word "lighthouse", which is nowhere else on the site, and a section "## Search titles in sections" with the word "marina", which is nowhere else on the site.
- The search window's code runs only in the browser and imports a CSS module, so its rules are tested through the search window, not with unit tests.
- Must not regress: the existing search tests in `test/e2e/api-reference.spec.ts` (a search result for an API field links to that field) and `test/e2e/accessibility.spec.ts` (the keyboard in the search window, and the selected result for screen readers), and the breadcrumb above the title of an article and an API page.
- Commands: `npm test` in this repository, which runs `npm run check`, `npm run test:build` and `npm run test:e2e`.

## Test Coverage
- **AC-001:** A search for "search titles" gives the result "Search titles" with no section line, linked to `/guide/search-titles` without `#`, although the section "Search titles in sections" matches too; opening it shows the top of the page.
- **AC-001:** A search for "callouts" gives the result "Callouts" linked to `/guide/callouts` without `#`, and with no section line.
- **AC-002:** The result "Search titles" shows the path "Guide › Components" above its title; the result "Callouts" shows "Guide › Components".
- **AC-002:** The result for the API page `/orders/create-order` shows the path "API › Orders".
- **AC-002:** The result for the landing page `/` shows the path "Home".
- **AC-002:** The name of a result for screen readers starts with its title, and the path comes after it (NFR-001).
- **AC-003:** A search for "marina" gives the result "Search titles" with the section line "Search titles in sections", linked to `/guide/search-titles#search-titles-in-sections`; opening it shows that section.
- **AC-003:** A search for "lighthouse", which is only in the text before the first heading, gives the result "Search titles" with no section line, linked to `/guide/search-titles` without `#`.
- **AC-003:** The existing test of a search for an API field still links to that field, with the field's name as the section line.
- **AC-004:** Checked in review: the search window keeps the order of Pagefind's results, and the change doesn't touch the call to `pf.search` or the Pagefind indexer.
- **Breadcrumb:** The breadcrumb above the title of `/guide/callouts` still reads "Home › Guide › Components › Callouts", and of `/orders/create-order` "Home › API › Orders" and the operation's name.
