# Table of contents doesn't follow the marked heading: Technical Plan

**Problem:** [problem.md](./problem.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`, in `src/app/layout/toc/Toc.tsx`. The box is the `<aside>` with `.tocArea` in `src/app/components/Content.tsx`, the parent element of the `<nav>` that `Toc` renders.
- **FR-001:**
  - `Toc` holds a ref to its `<nav>`.
  - `Toc` has an effect that runs when `activeId` changes. It finds the marked link in the `<nav>`, and compares the link's `getBoundingClientRect()` with the box's.
  - When the link's bottom is below the box's bottom, the effect calls `box.scrollBy({ top: linkBottom - boxBottom, behavior: 'smooth' })`. When the link's top is above the box's top, it calls `box.scrollBy({ top: linkTop - boxTop, behavior: 'smooth' })`. Otherwise it does nothing.
  - When the marked link is the first link and the box's `scrollTop` is above 0, the effect calls `box.scrollTo({ top: 0, behavior: 'smooth' })` instead.
- **FR-002:**
  - The effect runs only when `activeId` changes, so a scroll of the box by hand stays until the next marked heading.
- **FR-003:**
  - `Toc` holds a ref `clickScrollingRef`. `handleClick` sets it to `true` before it calls `scrollIntoView`.
  - While `clickScrollingRef` is `true`, the effect of FR-001 doesn't scroll the box.
  - A `scroll` listener on `window` sets `clickScrollingRef` back to `false` once no `scroll` event has come for 150 milliseconds. `handleClick` starts the same 150 milliseconds, so a click that doesn't scroll the article also ends the quiet time. `Toc` removes the listener when it unmounts.
- **Tests:**
  - `examples/components/content/en/guide/code.md` has six more sections at its end, CSS, HTML, SQL, Diff, JSX and TSX, so that the table of contents overflows its box and every heading of the page can be marked.
  - `test/e2e/` has a test, on a built example site in a short window, that checks AC-001 to AC-005.

## Decisions
- **D-001:** Scroll the box with `box.scrollBy`, because it scrolls only the box, as FR-001 requires. Rejected: `link.scrollIntoView({ block: 'nearest' })`, which also scrolls every scrollable ancestor, such as the window, when the link isn't in view there.
- **D-002:** Find the box as the `<nav>`'s parent element, because `Content.tsx` owns the box and its styles, and `Toc` is rendered only there. Rejected: moving `position: sticky` and `overflow-y: auto` onto the `<nav>`, which changes the layout of `Content.module.css` for no gain; and passing a ref from `Content.tsx`, which adds a prop for one element that is always the parent.
- **D-003:** Scroll the box with `behavior: 'smooth'`, because every other scroll on the site is smooth (`Toc.tsx`, `Heading.tsx`, `FieldTree.tsx`). Rejected: an instant jump, which would be the only one on the site.
- **D-004:** End the click's quiet time 150 milliseconds after the last `scroll` event, because every browser sends `scroll` events. Rejected: the `scrollend` event, which not every Safari version sends; and ending it when the clicked heading is marked, which never happens when the heading is too near the end of the article to reach the top of the window.
