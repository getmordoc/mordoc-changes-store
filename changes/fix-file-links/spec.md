# Links to files show "page not found": Specification

**Problem:** [problem.md](./problem.md)

## Acceptance Criteria
- **AC-001:** The reader clicks a link to a file in `public`, such as `/images/route-map.jpg`, and the browser opens or downloads the file. This holds for a link in the text of a page, a button, a card, the side and top navigation, the header and the footer.
- **AC-002:** The reader clicks a link to a page or an API page, and the page opens without the whole site loading again, as today.

## Functional Requirements

### FR-001: Links to files
A link to a file in `public` asks the server for the file, so the browser opens it, such as an image, or downloads it, such as a ZIP file. It opens in the same tab.

- This holds in the text of a page, with `[text](/files/guide.pdf)` or the `link` tag, and for a button, a card, the side and top navigation, the header and the footer.

### FR-002: Links to pages, headings and other websites
A link to a page or an API page opens it in the app, without loading the whole site again. A link to a heading on the same page scrolls to it, and a link to another website opens in a new tab, as today.

- A link with another scheme, such as `mailto:info@example.com`, opens as the browser does it, in the same tab.

## Non-Functional Requirements
None

## Boundaries
- None

## Constraints
- None

## Risks
- None

## Open Issues
- None
