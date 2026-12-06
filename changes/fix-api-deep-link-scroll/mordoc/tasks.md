# Deep links to nested API fields land at the top of the page: Tasks

**Change:** `fix-api-deep-link-scroll`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [ ] **T-001 (FR-001, FR-002, FR-003): Add an API reference to the components example site**

  Give the components example site an OpenAPI spec with the operation **Create order**, with the nested fields, the `payment` variants and the `404` response that `plan.md` names, and link to it from the site's navigation. The site builds, and `/orders/create-order` shows the operation and is found by search.

- [ ] **T-002 (FR-001, FR-002): Test links to nested fields, and see them fail without the fix**

  Add the browser tests of AC-001 and AC-002 in `qa.md`: links opened in a new tab, a search result, and the Back button. Run them on the code before the fix, and record that each one fails.

- [ ] **T-003 (FR-001, FR-002): Scroll to the field once it is visible**

  When the address names a field, the operation page remembers it, expands its parents and selects its response tab. It scrolls to the field after the first render in which the field is visible, and then forgets it. The tests of T-002 pass.

- [ ] **T-004 (FR-003): Stop the pending scroll when the reader acts**

  Expanding or collapsing a field, or clicking a response tab, makes the page forget the field it was going to scroll to.

- [ ] **T-005 (FR-003): Test that the page scrolls only in response to a link**

  Add the browser tests of AC-003 in `qa.md`: no jump after the reader expands and collapses fields and switches response tabs, a field in a variant that isn't selected, and an address that names no field.
