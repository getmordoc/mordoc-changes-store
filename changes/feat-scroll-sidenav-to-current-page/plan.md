# Show the current page in the side navigation: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- **FR-001, FR-002, FR-003:**
  - `src/app/index.html` has a marker `<!--html-class-->` in the `class` attribute of `<html>`.
  - Mordoc's Vite plugin (`src/cli/vite/plugin.ts`) replaces the marker in `transformIndexHtml` with `has-topnav` when the site has a top navigation, and with nothing when it has not.
  - `src/app/layout/sidenav/Sidenav.tsx` has a function `revealCurrentLink(link)` that finds the nearest ancestor of the link that scrolls vertically, and, when the link is not fully inside it, sets that ancestor's `scrollTop` so the link is in its middle.
  - The page link and the linked category title in `SidenavNode` each have a ref, and call `revealCurrentLink` in an effect when they become the current page.

## Decisions
- **D-001:** Each link reveals itself in an effect when it becomes the current page, because a link inside a closed category exists only after its category opens. Rejected: one effect in `Sidenav` on each URL change, which runs before the category opens.
- **D-002:** Set `scrollTop` on the scrolling ancestor, because only the side navigation may scroll. Rejected: `scrollIntoView`, which can also scroll the page.
- **D-003:** Find the scrolling ancestor from the link, because `Sidenav` does not own the box it scrolls in; `App` does. Rejected: passing a ref from `App` into every `SidenavNode`.
- **D-004:** Mordoc's Vite plugin writes `has-topnav` on `<html>` in the page template, because the header must have its final height before the side navigation scrolls, and before the page's script runs. Rejected: setting the class in a layout effect in `App`, which fixes the order of the effects but still lets the header grow once the script runs.
- **D-005:** The plugin writes the class in `transformIndexHtml`, because the build and the dev server both send the template through it, and whether a site has a top navigation is the same for all its pages. Rejected: filling the marker in `ssg-runner.ts` and in the dev server separately.
