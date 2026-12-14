# Dark mode color tests: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** A contributor who runs the browser tests sees each existing test run once, in light mode.
- **AC-002:** A contributor sees the browser tests fail when a text on a page of the components example site has the same background color in light and dark mode.

## Functional Requirements

### FR-001: Existing tests in light mode
Each existing browser test runs once, in light mode. A test that checks colors checks the light mode colors.

- The test that switches the theme still switches from light to dark mode and back.

### FR-002: Dark mode backgrounds
A test opens every page of the components example site in light and in dark mode, and fails for each visible text whose background color is the same in the two modes. It also checks the search with results and the mobile menu.

- The background color of a text is the color of the nearest element behind it that has one.
- A text over a background image isn't checked, because the image is its background.
- Two backgrounds stay the same on purpose: the accent color of a primary button, and the color of an API operation's method, such as blue for POST.
- A failure names the page and the text, with its colors.

## Non-Functional Requirements

### NFR-001: Test time
The browser tests take less time than before this change.

## Boundaries
- None

## Constraints
- None

## Risks
- A text with a fixed color on a background that changes passes, even when it is hard to read in dark mode. The parked change `test-text-contrast` finds it, and the idea `fix-component-colors-follow-theme` removes the fixed colors.

## Open Issues
- None
