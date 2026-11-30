# Links to files show "page not found": Technical Plan

**Problem:** [problem.md](./problem.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- `src/app/components/link/link-kind.ts` has `linkKind(link)`, which gives the kind of a link the way the app opens it:
  - `heading` for a link that starts with `#`;
  - `website` for a link that starts with `http://`, `https://` or `//`;
  - `page` for a link whose path, without the part from `?` or `#`, is the `routePath` of a page in `virtual:mordoc/pages-index`, also an API page;
  - `other` for every other link: a file in `public`, or a link with another scheme, such as `mailto:`.
- `src/app/components/link/SiteLink.tsx` renders a link of each kind: a React Router `<Link>` for `page`, `<a target="_blank" rel="noopener noreferrer">` for `website`, and `<a>` for `heading` and `other`. It takes the `className`, `title`, `onClick`, `aria-current` and children of a link.
- **FR-001:**
  - `ContentLink`, `Button`, `Card`, `HeaderLinks`, `Footer` and the link of a page in `Sidenav` render their link with `SiteLink`; their own `isExternal` functions are removed.
  - `Sidenav` (a group with a page of its own) and `Topnav` render a `NavLink` when `linkKind` gives `page`, and an `<a>` with the same class otherwise, because a `NavLink` shows the current page.
- **FR-002:**
  - The links of the kind `page` stay a React Router `<Link>` or `NavLink`, so a page opens in the app.

## Decisions
- **D-001:** The app tells a page from a file by the pages it knows, `virtual:mordoc/pages-index`, because a React Router link only works for a route the app has: every other link has to ask the server. Rejected: marking file links when the links are prepared, which needs a mark on every kind of link in the configuration and the pages; and shipping the list of files in `public` to the browser, which can be long.
- **D-002:** One `SiteLink` and one `linkKind` decide for every place that renders a link, because each component had its own copy of `isExternal`. Rejected: adding the check to each component.
- **D-003:** A file opens in the same tab, like a link to a page, because the reader expects a link inside the site to stay in the tab. Rejected: a new tab, as for another website.
