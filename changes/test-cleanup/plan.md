# Test cleanup: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- **FR-001:**
  - `test/e2e/helpers.ts` has `openPage(page, path, theme = 'light')`, which replaces `openPageInTheme`, and every browser test opens its pages with it.
  - `test/e2e/helpers.ts` has `findSearchResult`, which replaces `findResult` in `search.spec.ts` and `findSearchResult` in `api-reference.spec.ts`.
  - `test/e2e/helpers.ts` has `scrollY`, `ROUTE_MAP` and `sitePages`, used by every test that needs them.
  - `test/build/content-loader.test.ts` uses `testSite('errors')`.
- **FR-002:**
  - `test/e2e/components.spec.ts` checks fonts and colors with `toHaveCSS`, and has no `computed`.
  - `test/e2e/toc.spec.ts` has one function that waits until an element stands still for 10 frames, used where it waited 300 ms and in the two places that wait for a scroll to end.
- **FR-003:**
  - The check that a search result's path is above its title compares the two positions with `toBeLessThan`.
  - `test/build/api-names/expected.txt` lists the problems of the `api-names` site, and its test compares them as the other sites' tests do.
- **FR-004:**
  - `test/build/validation.test.ts` is split into `build-problems.test.ts`, `preview.test.ts` and `lowercase-paths.test.ts`; the three tests that only read the built `links` site share one build.
  - The breadcrumb test moves from `search.spec.ts` to `components.spec.ts`.
  - Helpers come before the tests in each file, and the comments of `expectClipboard`, `checkEntry` and the helpers of `sequence-diagram.test.ts` say what they do.

## Decisions
- **D-001:** Keep the 100 ms retry when the search is opened, because the page adds its listener only after hydration and gives no signal for it. Rejected: waiting for a fixed time before the first key press.
