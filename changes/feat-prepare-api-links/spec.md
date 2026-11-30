# Prepare the links of the API pages: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** The reader opens the page of the operation `createPayment` of the API with the id `Shop` at `/api/shop/create-payment`, and in the language `pt-BR` at `/pt-br/api/shop/create-payment`.
- **AC-002:** The author writes a link in an API text in any letter case, such as `/Guide`, and the link in the built site goes to `/guide`.
- **AC-003:** The author writes a link to an API page in any letter case, such as `/API/Shop/Create-Payment`, on a page, in the navigation, header or footer, or in an API text, and the link in the built site goes to `/api/shop/create-payment`.
- **AC-004:** The author sees an error when a link in an API text leads to no page or has no slash at the start.
- **AC-005:** The author sees an error when a link leads to no API page, such as `/api/shop/create-payment` after the operation was renamed to `addPayment`.
- **AC-006:** The author sees one error, not two, for a link in the navigation that leads to no page, also when it starts with the route prefix of an API.
- **AC-007:** The author sees the same errors in the preview as in the build, and the preview keeps running.
- **AC-008:** The author sees an error when an API id, route prefix or `operationId` doesn't make a working path, such as the `operationId` `支払い作成` or the route prefix `/my api`.

## Functional Requirements

### FR-001: Lowercase paths of API pages
The path of an API page is the route prefix of its API and the name of its operation, in lowercase: the id `Shop` and the operation `createPayment` give `/api/shop/create-payment`.

- A route prefix in `config/api.yaml` becomes lowercase: `routePrefix: /Reference/Payments` gives `/reference/payments/create-payment`.
- The language in the path is lowercase too: `pt-BR` gives `/pt-br/api/shop/create-payment`.
- Folders named after the id keep its letter case: the id `Shop` still uses `api/enrichment/Shop/` and `api/examples/Shop/`.

### FR-002: Links in API texts
The API texts are the descriptions in the spec files and the files in `api/enrichment/<id>/operations/` and `api/enrichment/<id>/schemas/`. A link in an API text is prepared like a content link on a page, as feat-prepare-content-links describes.

- `/Guide` becomes `/guide`, and `/Guide#Setup` becomes `/guide#Setup`.
- A link to a file in `public`, to another website, to an e-mail address or to a heading isn't changed or checked.

### FR-003: Links to API pages
A link that starts with the route prefix of an API is a content link too: it becomes lowercase and must lead to an API page or a page. This holds for links on pages, in the navigation, header and footer, and in API texts.

- `/api/shop/create-payment` leads to an API page as long as the spec has the operation `createPayment`.
- A link to an API page in another language, such as `/de/api/shop/create-payment`, leads to an API page.

### FR-004: Errors for links
The author sees an error for each link of FR-002 and FR-003 that leads to no page, and for each link in an API text that has no slash at the start. These are the same errors as for links on pages.

- An error in an enrichment file names the file, the link and the line.
- An error in a spec file names the spec file, the link, and the operation or schema whose description has the link.
- Any other Markdoc mistake in a description in a spec file, such as an unknown tag, is an error too, as it is in an enrichment file.

### FR-005: One check for navigation links
Each link in the navigation is checked once, with the errors of FR-004.

- An `operation:` entry with an operation that no spec has still gives its own error.
- The warning for operations that have no entry in the navigation stays.

### FR-006: Errors in the build and the preview
Mordoc lists every error of FR-004 in its one list of problems, together with the other problems in the content.

- `mordoc build` stops after the list when it has an error.
- The preview lists the same errors when it starts, and again after each file that is saved. It keeps running.

### FR-007: Names that make the path of an API page
The author sees an error, with the file and the name, for each API id, route prefix and `operationId` that doesn't follow these rules. An API or operation with such a name gets no page.

- The id has only letters a-z and A-Z, digits, `-` and `_`, and starts with a letter or digit, like the name of a page: `shop` and `Shop_2` are right, `_shop` is wrong.
- Each part of the route prefix between slashes follows the same rule: `/reference/payments` is right, `/my api` and `/../x` are wrong. The route prefix `/` puts the API pages at the start of the site.
- The `operationId` has only letters a-z and A-Z, digits, `-`, `_` and `.`, and starts with a letter or digit: `createPayment` and `payments.create` are right, `支払い作成`, `größe` and `__` are wrong.

## Non-Functional Requirements
None

## Boundaries
- Mordoc never changes the author's files or the spec files, because they belong to the author or to the team that makes the API.

## Constraints
- It is released in Mordoc 2.2.0, together with the other parts of the lowercase paths work.

## Risks
- API pages with capital letters in their id, route prefix or language get a new URL, such as `/api/shop/create-payment` instead of `/api/Shop/create-payment`. Bookmarks and links on other websites to the old URL lead nowhere. The release notes for 2.2.0 say this.
- A spec file with a link that leads to no page, a link without a slash at the start, another Markdoc mistake in a description, or an `operationId` that breaks the rules of FR-007 stops the build. The author can't always fix the spec file, because another team makes it.

## Open Issues
- None
