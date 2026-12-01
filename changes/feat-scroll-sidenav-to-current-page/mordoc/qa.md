# Show the current page in the side navigation: QA Plan

**Change:** `feat-scroll-sidenav-to-current-page`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- A functional build test in `test/build/` checks the built HTML of a site with a top navigation and of a site without one.
- The components example site gets a category that is also a page: Text, which opens the page `/guide/text`.
- Functional e2e tests in `test/e2e/components.spec.ts` on the components example site, in a browser window low enough that the side navigation does not fit.
- The existing side navigation tests must keep passing.
- Run `npm test`.

## Test Coverage
- **AC-001:** Open `/guide/code`, the last page in the side navigation, in a window 300px high, on the components example site, which has a top navigation. Its link is fully inside the visible part of the side navigation, and the page itself is not scrolled. Open `/guide/text` in the same window: the link of the Text category is fully inside the visible part of the side navigation. The built HTML of a site with a top navigation has `class="has-topnav"` on `<html>`, and of a site without one, not.
- **AC-002:** Open `/guide/callouts`, near the top of the side navigation, in the same window, and click Cards in the side navigation. The side navigation is not scrolled.
- **AC-003:** Open `/guide/code` in a phone-sized window 300px high, and open the menu. The link of Code is fully inside the visible part of the menu.
