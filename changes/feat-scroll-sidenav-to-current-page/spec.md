# Show the current page in the side navigation: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** A reader who opens a page whose link is far down the side navigation sees that link in the side navigation without scrolling it.
- **AC-002:** A reader who opens a page whose link is already in view sees the side navigation from its top, as before.
- **AC-003:** A reader on a phone who opens a page whose link is far down the menu sees that link when they open the menu.

## Functional Requirements

### FR-001: Scrolling the side navigation to the current page
When the link of the current page is out of view in the side navigation, the side navigation scrolls so that the link is in its middle. Only the side navigation scrolls; the page stays where it is.

- This happens when a page opens from outside the site, such as from a search result, and when the reader goes to another page inside the site.
- A category that is also a page counts as the link of that page.
- The scroll is immediate, without animation.

### FR-002: Leaving the side navigation in place
When the link of the current page is already fully in view, the side navigation does not scroll.

- A reader who clicks a link in the side navigation sees the side navigation stay where it is.

### FR-003: The menu on a phone
On a phone, the menu shows the current page's link by FR-001 and FR-002 when the reader opens it.

## Non-Functional Requirements

None

## Boundaries
- None

## Constraints
- None

## Risks
- The page shows before its script runs, so on a slow connection a reader may see the side navigation jump from its top to the current page once.

## Open Issues
- None
