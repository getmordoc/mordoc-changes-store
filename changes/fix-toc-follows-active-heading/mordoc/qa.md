# Table of contents doesn't follow the marked heading: QA Plan

**Change:** `fix-toc-follows-active-heading`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Functional browser tests only, in a new file `test/e2e/toc.spec.ts`, on the components example site that `playwright.config.ts` builds and serves, in the `light` and `dark` projects. The marking depends on the browser's layout and scrolling, which no unit test can reach.
- Each test opens `/guide/code` in a window 1400 pixels wide and 380 pixels tall, as in the steps to reproduce, so the table of contents is shown and its entries are taller than its box. The page has the six sections that T-003 adds, so "Shown as written" is far enough from the end of the article to be marked.
- A test scrolls the article inside the page, 30 pixels a frame as a reader's smooth scroll does, never by a jump, because a larger step can carry a heading past the narrow band where it is marked. In a window this short, a scroll can still pass a heading without marking it, so a test doesn't expect every heading to be marked.
- An entry counts as wholly inside the box when its edges are at most 1 pixel past the box's edges, because a scroll can end a fraction of a pixel past them.
- A test reads places with `getBoundingClientRect()`. Each time the marking moves, it waits frame by frame until the box stops scrolling, and checks the box then, not with fixed waits.
- Must not regress: clicking an entry scrolls the article to its heading and marks it, and the existing browser tests in `search.spec.ts`, `components.spec.ts`, `api-reference.spec.ts` and `accessibility.spec.ts`.
- Commands: `npm run check`, `npm run test:build` and `npm run test:e2e` (which builds first), or `npm test` for all three.

## Test Coverage
- **AC-001:** Scroll the article down to its end. Each time the marking moves, expect the marked entry to lie wholly inside the box, and expect "Shown as written" and, last, "TSX" to be marked on the way. This test follows the steps to reproduce and fails without the fix, at the step where "With variables" is marked.
- **AC-002:** Scroll the article to its end, then up to its top. Each time the marking moves, expect the marked entry to lie wholly inside the box. At the top, expect "JavaScript" to be marked and the box's `scrollTop` to be 0, so that the title of the table of contents shows.
- **AC-003:** Scroll the article down by one step from the top, so that "TypeScript" or another entry already in the box is marked. Expect the box's `scrollTop` to stay 0.
- **AC-004:** Scroll the article to a set place where the marked entry is below the box before the fix, such as the "Shown as written" heading. Expect the box's `scrollTop` to grow, and the window's `scrollY` to stay where the test put it.
- **AC-005:** With the article at the top, scroll the box by hand to its end, then click "Shown as written". During the article's scroll, sample the box's `scrollTop` and expect it never to change. When the article stops, expect "Shown as written" to be marked and wholly inside the box, at the same place where it was clicked.
- **FR-002:** With the article at the top, scroll the box by hand to its end. Expect the box to keep that `scrollTop` while nothing else happens. Then scroll the article until another heading is marked, and expect the box to scroll to show that entry.
