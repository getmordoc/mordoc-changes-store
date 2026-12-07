# Deep links to nested API fields land at the top of the page: Specification

**Problem:** [problem.md](./problem.md)

## Acceptance Criteria
- **AC-001:** A reader who opens a link to a nested request or response field in a new tab sees the operation page with that field at the top of the content area, every time, at any nesting depth.
- **AC-002:** A reader who clicks a search result or an in-site link that leads to a nested field sees the operation page with that field at the top of the content area, every time.
- **AC-003:** After the page has scrolled to the field, the reader can expand and collapse fields without the page jumping back to it.

## Functional Requirements

### FR-001: Scrolling to a nested field when the page opens
When an operation page opens at an address with a `#` that names a field, the page expands every parent of the field and then scrolls to the field. The scroll happens only once the field is visible on the page, so it doesn't depend on how fast the page loads.

- This applies to every depth: `#customer.email` (one level), `#customer.address.city` (two levels) and deeper.
- A field in a response opens that response's status tab first, as it does today: `#response-404-error.code` selects the **404** tab.
- The field lands below the header, not under it.

### FR-002: Scrolling to a nested field after navigating inside the site
When the reader reaches an operation page from a search result or a link on another page of the site, the page follows FR-001. When the reader is already on the operation page and the `#` changes to another field, such as with the browser's Back button, the page follows FR-001 for that field.

### FR-003: Scrolling only in response to a link
The page scrolls to a field only in response to a link, once for each `#` it opens. It never scrolls because the reader expanded or collapsed a field, or switched a tab, just as it doesn't today.

- When the `#` names no field on the page, or a field the page can't show, such as one in a variant tab that isn't selected, the page stays where it opens and shows no error. It doesn't scroll to that field later, when the reader expands a field or switches a tab.

## Non-Functional Requirements

### NFR-001: Reliability
The page scrolls to the field however long the page takes to expand the field's parents. A test that delays the expansion still lands on the field.

## Boundaries
- Field addresses stay as they are, such as `#customer.address.city`, so existing links in guide pages and shared URLs keep working.
- Nested fields still start collapsed when a page opens without a `#`.

## Constraints
- None

## Risks
- None

## Open Issues
- None
