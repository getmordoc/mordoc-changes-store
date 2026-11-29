# Prepare content links: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** The reader opens the page of `Guide/Image_Sizes.md` at `/guide/image_sizes`.
- **AC-002:** The author writes a link to a page in any letter case, such as `/Guide` or `/guide` for `Guide.md`, and the link in the built site goes to `/guide`.
- **AC-003:** The author sees an error, with the file and, when Mordoc knows it, the line, when a link leads to no page, such as `/old-page` after the page was renamed.
- **AC-004:** The author sees an error when a link to a page has no slash at the start, such as `./my-first-page.md` or `guide`.
- **AC-005:** The author sees the same errors in the preview as in the build, and the preview keeps running.

## Functional Requirements

### FR-001: Lowercase page paths
The path of a page is the names of its folders and its file, without `.md`, in lowercase: `Guide/Image_Sizes.md` gets `/guide/image_sizes`. The built site, the sitemap and the URL given to search engines use this path.

- The language in a path is lowercase too: `content/pt-BR/guide.md` gets `/pt-br/guide`.
- The author's files keep their names: only the path of the page is lowercase.

### FR-002: Content links
A content link is a link that starts with a slash and doesn't lead to a file in `public` or to an API page, such as `/guide` or `/de/guide`. Content links are in:

- links in the text of pages, with `[text](/guide)` or the `link` tag;
- buttons and cards in pages;
- the side and top navigation, the header and the footer.

### FR-003: Content links in any letter case
Mordoc makes each content link lowercase in the built site, so the author can write it in any letter case: `/Guide` becomes `/guide`.

- A variable in a link is filled in first.
- Anything from a `?` or `#` is kept as written: `/Guide#Setup` becomes `/guide#Setup`.
- A slash at the end is left out: `/guide/` becomes `/guide`.

### FR-004: Content links lead to a page
Each content link leads to a page of the site, in any language. Otherwise the author sees an error that names the file, the link and, when Mordoc knows it, the line.

- A link to a page in another language that falls back to the page in the default language, such as `/de/guide` without `content/de/guide.md`, leads to a page.
- A link to a file in `public` keeps its letter case and isn't a content link: `/images/Logo.png` leads to `public/images/Logo.png`.
- A link that starts with the route prefix of an API in `config/api.yaml`, such as `/api/shop/create-payment`, leads to an API page, stays as written and isn't checked.
- Links to other websites, such as `https://example.com`, e-mail addresses, such as `mailto:info@example.com`, and headings on the same page, such as `#setup`, aren't changed or checked.

### FR-005: A slash at the start
A link that is no link to another website, e-mail address or heading needs a slash at the start. Otherwise the author sees an error that asks for a slash at the start, or for `https://` when it is another website.

- `./my-first-page.md`, `my-first-page` and `example.com` give this error.

### FR-006: Errors in the build and the preview
Mordoc lists every error of FR-004 and FR-005 in its one list of problems, together with the other problems in the content.

- `mordoc build` stops after the list when it has an error.
- The preview lists the same errors when it starts, and again after each file that is saved, added, renamed or removed. It keeps running.

## Non-Functional Requirements

### NFR-001: The same on every system
The same site gives the same paths and errors on macOS, Linux and Windows.

## Boundaries
- Mordoc never changes the author's files, because they belong to the author.

## Constraints
- It is released in Mordoc 2.2.0, together with the other parts of the lowercase paths work.

## Risks
- Pages with capital letters in their path get a new URL, such as `/guide` instead of `/Guide`. Bookmarks and links on other websites to the old URL lead nowhere. The release notes for 2.2.0 say that Mordoc now validates file names and URL paths strictly, and that every page gets a lowercase URL.
- Authors can't build an existing site after this minor update until they fix links that lead to no page or have no slash at the start. The release notes say this.
- Until the API ticket, links in the texts for the API reference aren't changed or checked, while the pages already get their path in lowercase. A link such as `/Guide` in such a text leads nowhere, without an error. The API ticket is built before 2.2.0.
- The preview doesn't watch `public`. A link to a file that the author adds to `public` while the preview runs stays an error until the preview runs everything again, such as after a page is added, or is restarted.

## Open Issues
- None
