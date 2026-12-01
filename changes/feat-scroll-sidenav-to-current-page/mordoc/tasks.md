# Show the current page in the side navigation: Tasks

**Change:** `feat-scroll-sidenav-to-current-page`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-001, FR-002, FR-003): Scroll the side navigation to the current page**

  When a page link or a linked category title becomes the current page and is out of view, scroll only the side navigation so the link is in its middle.

- [x] **T-002 (FR-001, FR-002, FR-003): Give the header its final height before the script runs**

  Write the class for the top navigation row on `<html>` in the page template of a site with a top navigation, in the build and in the dev server.

- [x] **T-003 (FR-001, FR-002, FR-003): Test scrolling the side navigation to the current page**

  Test a page far down the side navigation, a page near its top, and a page far down the menu on a phone, as `qa.md` describes.

- [x] **T-004 (FR-001): Add a category that is also a page to the components example**

  Make the Text category in the side navigation of the components example open the page `/guide/text`, in place of its own Headings and tables item.

- [x] **T-005 (FR-001): Test a category that is also a page**

  Test that opening `/guide/text` shows the link of the Text category, as `qa.md` describes.
