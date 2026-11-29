# Prepare content links: QA Plan

**Change:** `feat-prepare-content-links`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Functional tests build test sites with the Mordoc command line, in `test/build/validation.test.ts`:
  - `test/build/errors/` gets the links that give an error, and `expected.txt` their errors, as for the other problems.
  - `test/build/links/` (new) is a site in English and `pt-BR` without errors. The test builds a copy of it in a temporary folder and checks the folders, the sitemap and the links in the built pages.
- Unit tests in `test/build/content-links.test.ts` call `prepareContentLink` and `prepareContentLinks` from the built code, `dist/core/content/content-links.js`, for the rules and edge cases of FR-003 to FR-005.
- The new test files have no space in their names, and no folder has two names that differ only in letter case.
- The existing build tests, the preview tests and the browser tests on `examples/components` must pass unchanged, apart from the new lines in `expected.txt`.
- Run `npm test`, which runs the checks, the build tests and the browser tests.

## Test Coverage
- **AC-001:** `test/build/links/` has `content/en/Guide/Image_Sizes.md` and `content/pt-BR/Guide/Image_Sizes.md`. The build gives `guide/image_sizes/index.html` and `pt-br/guide/image_sizes/index.html`, the sitemap has `/guide/image_sizes` and `/pt-br/guide/image_sizes`, and the canonical URL of the page is `https://links.example.com/guide/image_sizes`. The `pt-br` page has `lang="pt-BR"`, which shows that the app finds its language.
- **AC-002:**
  - A page in `test/build/links/` links to the page of AC-001 as `/Guide/Image_Sizes` with a Markdown link, the `link` tag with a variable, a `button` and a `card`, and as `/GUIDE/image_sizes/` and `/Guide/Image_Sizes#Top`. The side navigation, the header and a footer line link to it as `/Guide/Image_Sizes`, and the footer line has a translation for `pt-BR`. The built pages have `/guide/image_sizes`, `/guide/image_sizes#Top` and, in the `pt-br` footer, `/pt-br/guide/image_sizes`. A link to `public/images/Logo.png` and a link to `/api/shop/list-items` stay as written, and a link to `/PT-BR/Links`, a page that `pt-BR` shows from English, becomes `/pt-br/links`.
  - Unit tests: `prepareContentLink` gives back `#Top`, `//cdn.example.com/x.js`, `https://example.com/Guide` and `mailto:info@example.com` as written; keeps `?` and `#` parts as written; leaves out a slash at the end but keeps `/`; and keeps a file in `public` and a path under an API prefix as written, also with the prefix `""` of `routePrefix: "/"`. `prepareContentLinks` prepares a top navigation item, and changes a footer line and its key in the translations in the same way.
- **AC-003:**
  - `test/build/errors/` gets a page with a link to `/old-page`, which gives an error with the file and line, and a side navigation item, a header link and a footer line with a link to `/old-page`, which give an error with the file and without a line.
  - Unit tests: `prepareContentLink` gives the error for `/old-page`, and for `/images/logo.png` when the file in `public` is `Logo.png`. `prepareContentLinks` gives the error for a link in the side navigation of a top navigation item with the file of that side navigation.
- **AC-004:**
  - `test/build/errors/` gets a page with the links `./my-first-page.md`, `my-first-page` and `example.com`, which each give the error that asks for a slash at the start.
  - Unit tests: `prepareContentLink` gives this error for `guide`, `./my-first-page.md` and `example.com`.
- **AC-005:** The existing preview test compares the problems the preview prints when it starts with `expected.txt`, so it covers every new error, and checks that the preview still answers. A preview test on `test/build/links/` saves `headernav.yaml` with a link to `/old-page` and checks its error, and saves a translation file and checks that the navigation the preview serves still links to the API page.
