# Test cleanup: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- **FR-001:**
  - `test/e2e/helpers.ts` has `openPage(page, path, theme = 'light')`, which replaces `openPageInTheme`, and every browser test opens its pages with it. It stores the theme before the page loads, so `playwright.config.ts` stores none.
  - `test/e2e/helpers.ts` has `findSearchResult`, which replaces `findResult` in `search.spec.ts` and `findSearchResult` in `api-reference.spec.ts`.
  - `test/e2e/helpers.ts` has `scrollY`, `ROUTE_MAP` and `sitePages`, used by every test that needs them.
  - `test/build/test-sites.ts` has `expectedProblems`, `sorted` and `STACK_LINE`, used by the build tests that need them.
  - `test/build/content-loader.test.ts` uses `testSite('errors')`.
- **FR-002:**
  - `test/e2e/components.spec.ts` checks fonts and colors with `toHaveCSS`, and has no `computed`.
  - `test/e2e/toc.spec.ts` has `waitUntilStill`, which waits until the box or the article stands still for 10 frames, used where it waited 300 ms and where it waited for the article's scroll to end. `scrollArticle` keeps its own wait, because it runs in the page.
- **FR-003:**
  - The check that a search result's path is above its title compares the two positions with `toBeLessThan`.
  - `test/build/api-names/expected.txt` lists the API errors of the `api-names` site, which Mordoc prints under one problem, each on a line that starts with `✗`, and its test compares them exactly.
- **FR-004:**
  - `test/build/validation.test.ts` is split into `build-problems.test.ts`, `preview.test.ts` and `lowercase-paths.test.ts`; the five tests that only read the built `links` site share one build, which `copySiteForAllTests` in `test-sites.ts` copies.
  - The breadcrumb test moves from `search.spec.ts` to `components.spec.ts`.
  - Helpers come before the tests in each file, and the comments of `expectClipboard`, `checkEntry` and the helpers of `sequence-diagram.test.ts` say what they do.

## Decisions
- **D-001:** Keep the 100 ms retry when the search is opened, because the page adds its listener only after hydration and gives no signal for it. Rejected: waiting for a fixed time before the first key press.
