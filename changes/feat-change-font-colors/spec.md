# Change the font sizes and colors: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** The reader sees a page title of 34px and headings that get smaller from H2 down to H6.
- **AC-002:** The reader sees the pages in the side navigation in regular weight, the current page in bold, and a page at the top, such as Overview, in line with the pages inside the categories.
- **AC-003:** The reader sees code on a light grey background under a darker grey title bar, and on a dark background in dark mode.
- **AC-004:** The reader sees a very light grey header with a white search field in light mode.
- **AC-005:** The reader sees a light grey hero banner on a landing page whose site sets no hero color.
- **AC-006:** The reader sees grey bars with a band of another grey moving across while a page loads, in light and dark mode.
- **AC-007:** A site owner who sets a color in their own style file, such as the hero color, sees that color instead of Mordoc's.
- **AC-008:** The reader of Mordoc's own documentation site sees Mordoc's default colors.
- **AC-009:** The reader sees code in the code font of their system in every browser, such as Menlo in Chrome and Safari on macOS, never in Courier.

## Functional Requirements

### FR-001: Heading sizes
The headings on a page are smaller: the page title (H1) is 34px, H2 26px, H3 22px, H4 19px, H5 17px and H6 16px.

- The description under the page title keeps the size of body text, 16px.

### FR-002: Material Design colors
Each color that is within a barely visible difference of a Material Design color uses that exact color, in light and dark mode: text, borders, hover backgrounds, callouts, diagrams, the API method badges and required fields, and the header's language picker, theme switch and search field.

- The red accent color becomes Material Deep Orange 800, `#d84315`, instead of `#d64518`.

### FR-003: Side navigation
The side navigation shows its pages and category titles in regular weight, and the current page in bold. The font sizes stay, also the small category titles.

- A page at the top level next to categories, such as Overview, lines up with the pages inside the categories.
- A side navigation with only pages and no categories looks as it does today.

### FR-004: Code blocks
A code block has a title bar of `#eeeeee` above code on `#fafafa`, and in dark mode a title bar of `#121212` above code on `#1e1e1e`.

- A code block without a language has the same background as the code in other code blocks.
- The code is 13px at the browser's default font size, and grows with the font size the reader sets in their browser.
- The copy button gets a slightly darker background on hover in light mode, and a slightly lighter one in dark mode.
- The highlight colors of the code stay as they are.

### FR-005: Header and search field
In light mode the header is `#fafafa` and the search field on it is white. In dark mode both stay as they are.

### FR-006: Hero banner
A hero banner is `#f5f5f5` in light mode and `#1e1e1e` in dark mode, when the site sets no hero color of its own. Its description text is `#616161` in light mode, so it stays readable on the grey.

### FR-007: Loading placeholder
While a page loads, its placeholder shows grey bars of `#eeeeee` with a lighter band of `#fafafa` moving across, and in dark mode bars of `#2e2e2e` with a lighter band of `#383838`.

### FR-008: The site owner's styles
Each color of FR-002 to FR-007 is a setting that a site owner can change in their own style file, as with the other color settings today. The code background and the hover color of the copy button of FR-004, and the two colors of FR-007, are new settings.

### FR-009: Mordoc's documentation site
Mordoc's own documentation site has no style files of its own, so it shows Mordoc's default colors and font sizes.

### FR-010: Code font
Code, in code blocks, inline and in the search shortcut in the header, uses the code font of the reader's system: Menlo on macOS, Consolas on Windows, and the system's default code font elsewhere.

## Non-Functional Requirements

### NFR-001: Contrast
All text that this change gives a new color or background has a contrast of at least 4.5:1, in light and dark mode.

## Boundaries
- None

## Constraints
- The text font stays Inter, and Mordoc ships no new font.

## Risks
- Sites without their own hero color get a grey hero banner after updating, and sites without their own header color a light grey header.
- Sites that use Mordoc's default red get a red that is a hair more orange.

## Open Issues
- None
