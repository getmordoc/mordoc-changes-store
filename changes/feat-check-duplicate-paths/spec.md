# Check duplicate paths: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** The author sees an error when two things get the same path, such as:
  - two pages: `content/en/Setup.md` and `content/en/setup/index.md`;
  - a page and an API page: `content/en/api/shop/create-payment.md` and the operation `createPayment` of the API `shop`;
  - two operations: `createPayment` and `create_payment`;
  - a page and a file in `public`: `content/en/guide.md` and `public/guide/index.html`.
- **AC-002:** The author sees one error for each duplicate path, naming everything that claims it, and none of the pages that claim it is built.
- **AC-003:** The author sees the same errors in the preview as in the build, and the preview keeps running.

## Functional Requirements

### FR-001: Duplicate paths
A path is a duplicate when two or more of these claim it, with letter case ignored: a page, an API page and a file in `public`.

- A page or an API page claims its path: `content/en/Guide.md` claims `/guide`.
- A file in `public` claims its own path, and a file named `index.html` also claims the path of its folder: `public/guide` and `public/guide/index.html` both claim `/guide`.
- Paths in every language count, also a page that shows the page of the default language: `public/de/guide/index.html` and the page `/de/guide` that shows `content/en/guide.md` claim the same path.
- A page and a folder in `public` with the same name don't claim the same path: `content/en/images.md` and `public/images/logo.png` are both built.

### FR-002: The error for a duplicate path
The author sees one error for each duplicate path. It names the path and everything that claims it, in the same order every time.

- Example: `These get the same path '/guide' when letter case is ignored: content/en/guide.md, public/guide/index.html.`
- A page is named by its file, such as `content/en/guide.md`; an API page by its spec file and operation, such as `api/specs/shop.yaml operation createPayment`; a file in `public` by its file, such as `public/guide/index.html`.

### FR-003: What is built
No page and no API page that claims a duplicate path is built. A file in `public` is copied as it is.

- A link to a duplicate path that leads to no other page gives the error that it leads to no page.
- A duplicate path that only a page in another language claims, such as `/de/guide`, stops only that page: the page `/guide` is still built.
- A page in another language that shows the page of the default language, and an API page in another language, aren't built when their page in the default language isn't. They give an error only when a page that isn't such a copy, or a file in `public`, has their path too.

### FR-004: Errors in the build and the preview
Mordoc lists every error of FR-002 in its one list of problems, together with the other problems in the content.

- `mordoc build` stops after the list when it has an error.
- The preview lists the same errors when it starts, and again after a page or a file in `api/` is added, renamed or removed. It keeps running.

## Non-Functional Requirements
None

## Boundaries
- Mordoc never changes the author's files or the files in `public`, because they belong to the author.

## Constraints
- It is released in Mordoc 2.2.0, together with the other parts of the lowercase paths work.

## Risks
- A site with a page and a file in `public` at the same place built before, and now stops with an error. The release notes for 2.2.0 say this.
- The preview doesn't watch `public`. A file added to `public` while the preview runs is only checked when the preview runs everything again, such as after a page is added, or is restarted.

## Open Issues
- None
