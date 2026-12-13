# Table of contents doesn't follow the marked heading: Specification

**Problem:** [problem.md](./problem.md)

## Acceptance Criteria
- **AC-001:** When the reader scrolls down an article whose table of contents is taller than its box, the marked entry stays wholly inside the box.
- **AC-002:** When the reader scrolls back up the same article, the marked entry stays wholly inside the box.
- **AC-003:** When the marked entry is already wholly inside the box, the box doesn't scroll when the marking moves to it.
- **AC-004:** When the box scrolls to show the marked entry, the article stays where the reader scrolled it.
- **AC-005:** When the reader clicks an entry in the table of contents, the box stays still while the article scrolls to that heading.

## Functional Requirements

### FR-001: Showing the marked entry
When the marking moves to an entry that is wholly or partly outside the table of contents box, the box scrolls by the least distance that brings the entry wholly inside it.

- An entry below the box ends up at the bottom edge of the box. An entry above the box ends up at the top edge.
- When the marking moves to the first entry, the box scrolls to its top, so that the title of the table of contents shows.
- When the marking moves to an entry that is already wholly inside the box, the box doesn't scroll.
- Only the table of contents box scrolls. The article and the window keep their scroll position.

### FR-002: Scrolling the box by hand
The reader can still scroll the table of contents box by hand. The box scrolls again on its own only when the marking next moves to another entry that is outside the box, or to the first entry.

- Example: the reader scrolls the box to its end to read the last entries. The box stays there until the reader scrolls the article far enough to mark another heading.

### FR-003: Clicking an entry
When the reader clicks an entry in the table of contents, the box doesn't scroll while the article scrolls to that heading. The clicked entry stays where the reader clicked it.

- The box follows the marking again, as FR-001 says, once the article has reached the heading.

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
