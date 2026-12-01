# Change the font sizes and colors: QA Plan

**Change:** `feat-change-font-colors`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Browser tests in `test/e2e/components.spec.ts` open pages of `examples/components` and read the computed size, weight, color or position of an element. They run in the `light` and the `dark` project, so each check runs in both modes.
- The loading placeholder and a hero without a color of its own are checked by hand in the browser, because the placeholder shows only while a page loads, and the example site sets its own hero color.
- The contrast of NFR-001 is calculated from the colors for each text and its background that this change sets: body text, the side navigation, the search field, the hero description and code on the code background.
- `npm test` runs Biome, the build tests and the browser tests; every existing test keeps passing.

## Test Coverage
- **AC-001:** On the headings page, the page title is 34px, and H2 to H6 are 26px, 22px, 19px, 17px and 16px.
- **AC-002:** On the callouts page, the side navigation shows Cards in weight 400 and Callouts, the current page, in weight 600 and, in light mode, in `#d84315`; in dark mode the accent is mixed with white. The text of Overview starts at the same distance from the left as the text of the category title Components.
- **AC-003:** On the code page, a code block has a title bar of `#f5f5f5` and code on `#fafafa`, and in dark mode `#121212` and `#1e1e1e`.
- **AC-004:** On the home page, the header is `#fafafa` and the search field white; in dark mode the header is `#121212`, and the search field keeps its dark color.
- **AC-005:** By hand: in the preview of a site without its own hero color, such as `mordoc-docs`, the hero is `#f5f5f5` in light mode and `#1e1e1e` in dark mode.
- **AC-006:** By hand: with a slow network in the browser's developer tools, the placeholder of a loading page shows grey bars with a moving band in light and dark mode.
- **AC-007:** On the home page, the hero has the color of the example's own style file, `#f1f2f0`, and in dark mode `#24282b`.
- **AC-009:** On the code page, the code is 13px at the default font size and its font family is `"Menlo", "Consolas", monospace`. By hand: in Chrome and Safari on macOS, the code is shown in Menlo, not Courier.
