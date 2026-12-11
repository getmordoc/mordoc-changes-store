# Search results that show where a match is: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** When Pagefind finds a match in a page's title, the reader sees that page's result with no section line, and opening it shows the top of the page, also when a section further down the page matches too.
- **AC-002:** A reader sees, on each search result for a page in the side navigation, the page's path in the navigation, also for a page without headings below its title.
- **AC-003:** A reader who searches for a word that is in a section heading but not in the page title still sees that section's heading under the page title, and opening the result shows that section.
- **AC-004:** The search results come in the same order as before the change.

## Functional Requirements

### FR-001: Linking to the top of the page when its title matches
When Pagefind finds a match in the page title, the search result links to the top of the page. It shows no section line, and its excerpt is the text at the start of the page.

### FR-002: Linking to a section when the title doesn't match
When Pagefind finds no match in the page title, the search result links to the section that matched best, as it does now. It shows the section's heading under the page title, and the section's excerpt.

- When Pagefind finds the match only in the text before the first heading, the result links to the top of the page, with no section line.

### FR-003: The navigation path of a result
Each search result shows, above its title, the labels that lead to its page in the navigation, separated by "›". The path is the page's breadcrumb without "Home" and without the page itself: the top navigation section, if the site has one, then each group of the side navigation above the page.

- A page "Refunds" in the top navigation section "Guides", in the side navigation group "Payments", shows "Guides › Payments" above "Refunds".
- A page at the top of the side navigation, in a site without top navigation, shows no path.
- The home page of a language, such as `/` or `/de`, shows the path "Home", in the language of the site, as the first entry of the breadcrumb.
- Any other page that isn't in the navigation shows no path.
- The labels are in the language of the site the reader is on, as in the breadcrumb on the page.
- The path is text, not links: the whole result stays one link.

## Non-Functional Requirements

### NFR-001: Accessibility of the path
A screen reader announces the path as part of the result, after the page title, so the title stays the first thing the reader hears.

### NFR-002: Speed of showing the results
The results appear as fast as before the change: the path comes from navigation data that the page has already loaded, without a request to the server.

## Boundaries
- The ranking of Pagefind and the order of the results stay as they are: changing the ranking is a separate change.
- The Pagefind index stays as it is: the path comes from the browser, not from the index.

## Constraints
- The path follows the same navigation as the breadcrumb on the page, so the two never differ.

## Risks
- A long path, such as one four groups deep, can take more than one line in the search window on a phone. The path is cut with "…" at the end of the line, so the reader may not see its last group.
- A page that matches in its title, but whose section matches much better, now links to the top of the page. The reader has to scroll to the section.

## Open Issues
- None. Resolved: Pagefind's search in the browser reports a match in an `<h1>` with the weight exactly 7, checked on a built test page.
