# Dark mode color tests: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** A contributor who runs the browser tests sees each existing test run once, in light mode.
- **AC-002:** A contributor sees the browser tests fail when a text on a page of the components example site has the same color and background color in light and dark mode.

## Functional Requirements

### FR-001: Existing tests in light mode
Each existing browser test runs once, in light mode. A test that checks colors checks the light mode colors.

- The test that switches the theme still switches from light to dark mode and back.

### FR-002: Dark mode colors
A test opens every page of the components example site in light and in dark mode, and fails for each visible text whose color and background color are both the same in the two modes. It also checks the search with results and the mobile menu.

- The background color of a text is the color of the nearest element behind it that has one.
- Two texts keep their colors on purpose: white on the accent color, in a primary button, and white on the color of an API operation's method, such as POST.
- A failure names the page and the text, with its colors.

## Non-Functional Requirements

### NFR-001: Test time
The browser tests take less time than before this change.

## Boundaries
- None

## Constraints
- None

## Risks
- A component that changes only its text color, or only its background color, in dark mode passes, even when the result is hard to read. The parked change `test-text-contrast` checks that.

## Open Issues
- None
