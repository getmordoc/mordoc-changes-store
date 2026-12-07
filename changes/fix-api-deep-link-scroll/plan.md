# Deep links to nested API fields land at the top of the page: Technical Plan

**Problem:** [problem.md](./problem.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- The browser tests need an operation page with nested fields. The components example site in `examples/components` gets an API reference:
  - `examples/components/api/specs/orders.yaml` describes an operation **Create order**. Its request body has an object `customer` with a field `email`, and an object `customer.address` with a field `city`. Its request body also has an object `payment` with a `oneOf` of two variants: **Card**, with a field `cardNumber`, and **Bank transfer**, with a field `iban` and an object `accountHolder` after it. Its `404` response has an object `error` with a field `code`. The rest of the request body, such as an `items` list with several fields, pushes `customer` below the first screen.
  - `examples/components/config/api.yaml` lists that spec, so the site has the page `/orders/create-order`.
  - The site's navigation links to the API reference, so the build includes the page in search.
- **FR-001:**
  - `Operation` in `src/app/openapi/Operation.tsx` keeps the field it must scroll to in a ref, the pending field.
  - The effect that runs when the hash changes selects the field's response tab and expands its parents, as it does now, and sets the pending field. It no longer waits a frame and scrolls.
  - A layout effect in `Operation` runs after each render in which the hash, the expanded fields or the selected response changed. When the pending field is on the page and visible, it calls `scrollIntoView({ block: 'start' })` on it and clears the pending field.
  - The field's `scroll-margin-top` in `FieldTree.module.css` keeps it below the header, as it does now.
- **FR-002:**
  - Search results, links between pages and the Back button change the hash, which runs the effect of FR-001. Nothing else changes for them.
- **FR-003:**
  - The `toggle` callback in `Operation`, which expands and collapses a field, clears the pending field.
  - A click on a response tab clears the pending field.
  - A new hash replaces the pending field.
- Tests:
  - `test/e2e/api-reference.spec.ts` opens links to nested fields of **Create order**, and checks that the field is at the top of the content area.
  - The tests that open a link in a new tab or from search slow the browser's CPU 4 times with Chromium's CPU throttling, so the parents take longer to expand. The tests for response tabs and for FR-003 run at normal speed.
  - The tests in `test/e2e/api-reference.spec.ts` run in the `light` project only, and are skipped in the `dark` project.

## Decisions
- **D-001:** The scroll waits for the field to be visible after a render, because only then can `scrollIntoView` reach it, however long React takes to render the expanded parents. Rejected: scrolling one or more frames later, or after a timeout, which still guesses how long React takes.
- **D-002:** The scroll runs in a layout effect, because React runs it after the expanded parents are on the page and before the browser paints, so the reader doesn't see the top of the page first. Rejected: an effect that runs after the paint, which can show the top of the page for one frame.
- **D-003:** Expanding or collapsing a field, or clicking a response tab, clears the pending field, because the reader has taken over, and the page must not jump when one of those actions shows the field later (FR-003). Example: `#payment.iban` names a field of the **Bank transfer** variant, but **Card** is selected, so `iban` isn't on the page and the link doesn't scroll. If the pending field stayed, the page would jump to `iban` later, when the reader selects **Bank transfer** and then expands a field. Rejected: keeping the pending field until the field appears.
- **D-004:** The test operation goes in `examples/components`, because its README says it has every Mordoc component and page type, and an operation page is a page type it lacks. Its build is the only site the browser tests serve now. Rejected: a separate example site for the API reference, which needs its own build and a second web server in `playwright.config.ts`.
- **D-005:** The tests slow the CPU instead of changing React or the page's code, because they must use the site as a reader does. Without the fix, headless Chromium, which the browser tests use, failed to reach the field in 6 of 6 attempts at normal speed and at 4 and 6 times slower CPU. With the fix, the scroll no longer depends on speed, so slowing the CPU must not make it fail. Rejected: replacing `requestAnimationFrame` in the test, which ties the test to the code being replaced.
- **D-006:** Only the tests whose result depends on timing slow the CPU, because a slow CPU adds about 1.2 seconds to each page they open: 500–700 ms at normal speed became 1650–1760 ms at 4 times slower. Rejected: slowing the CPU in every test of the file, which adds that time to tests that don't race.
- **D-007:** The new tests run in the `light` project only, because expanding fields and scrolling to them work the same in both themes: neither the fix nor `FieldTree` reads the theme, so a `dark` run doubles the time and catches nothing. This is an exception to FR-003 of the done change test-e2e-components, which runs every test in both themes to check how components look in each. Rejected: running them in both projects, like the other browser tests.
