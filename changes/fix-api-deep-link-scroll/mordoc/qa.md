# Deep links to nested API fields land at the top of the page: QA Plan

**Change:** `fix-api-deep-link-scroll`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Browser tests in `test/e2e/api-reference.spec.ts`, on the built components example site served as static files, with its new operation **Create order** at `/orders/create-order`. They run in the `light` project only (D-007).
- "At the top of the content area" means: the field's top edge is below the header's bottom edge, and less than 100 pixels below it, and the page is scrolled down (`window.scrollY` > 0).
- The tests that open a link in a new tab or from search slow the CPU 4 times (D-006). Each opens the link in a new page, so nothing is cached from an earlier test.
- Every test fails when the page throws a JavaScript error, through the `failOnPageErrors` fixture in `test/e2e/helpers.ts`.
- Each test of AC-001 and AC-002 fails without the fix: before the fix is built, run it against the code of `main`, and record that it fails.
- The existing browser tests in `components.spec.ts` and `accessibility.spec.ts` keep passing with the new API reference in the components site. The build tests keep passing.
- Commands: `npm run check` and `npm test`.

## Test Coverage
- **AC-001:** Opening a link in a new tab, following the steps to reproduce:
  - Open `/orders/create-order#customer.address.city`, with the CPU slowed: **customer** and **address** are expanded, and `city` is at the top of the content area.
  - Open `/orders/create-order#customer.email`, with the CPU slowed: **customer** is expanded, and `email` is at the top of the content area.
  - Open `/orders/create-order#response-404-error.code`: the **404** response tab is selected, **error** is expanded, and `code` is at the top of the content area.
- **AC-002:** Navigating inside the site:
  - Open the home page, press Ctrl+K, type `city`, and click the result that leads to `/orders/create-order#customer.address.city`, with the CPU slowed: `city` is at the top of the content area.
  - Open `/orders/create-order#customer.email`, then reach `#customer.address.city` from search as above, then go back with the browser's Back button: the address ends in `#customer.email`, and `email` is at the top of the content area.
- **AC-003:** Scrolling only in response to a link:
  - Open `/orders/create-order#customer.address.city`, and wait until `city` is at the top of the content area. Scroll the page to the top, then expand **items**, collapse **customer** and click the **404** response tab: `window.scrollY` stays 0 after each action.
  - Open `/orders/create-order#payment.iban`, a field of the **Bank transfer** variant while **Card** is selected: the page doesn't scroll to `iban`, and shows no error. Select the **Bank transfer** tab, and note `window.scrollY`. Expand **accountHolder**: `window.scrollY` stays the same. This test fails if a reader's action doesn't clear the pending field.
  - Open `/orders/create-order#customer.nothing`, a field the operation doesn't have: the page stays at the top, and shows no error. The link opens **customer**, the parent named in the address. Collapse **customer**, expand it again, and expand **items**: `window.scrollY` stays 0 after each action.
