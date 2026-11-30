# Check duplicate paths: QA Plan

**Change:** `feat-check-duplicate-paths`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Unit tests in `test/build/duplicate-paths.test.ts` call `findDuplicatePaths` for the rules of FR-001 and the names of FR-002, and `checkDuplicatePaths` for the pages it leaves out in FR-003.
- Build tests in `test/build/validation.test.ts` build the new test site `duplicate-paths` with the Mordoc command line, and check the printed problems. A build with an error writes no site, so a page that isn't built shows as a link to it that leads to no page.
- The test site `duplicate-paths` has the languages `en` and `de`, and two pages with the same path, a page and an API page with the same path, two operations with the same path, a page and a file in `public` with the same path, a page and a folder in `public` with the same name, and a file in `public` with the path of a copy in `de`.
- The test site `errors` lists its duplicate pages with the new error.
- `npm test` runs Biome, the build tests and the browser tests; every existing test keeps passing.

## Test Coverage
- **AC-001:** The site `duplicate-paths` lists one error for each of `/setup` (`content/en/Setup.md`, `content/en/setup/index.md`), `/api/shop/create-payment` (`content/en/api/shop/create-payment.md`, `api/specs/shop.yaml operation createPayment`), `/api/shop/list-items` (`api/specs/shop.yaml operation listItems`, `api/specs/shop.yaml operation list_items`), `/guide` (`content/en/guide.md`, `public/guide/index.html`) and `/de/about` (`content/en/about.md`, `public/de/about/index.html`), and stops the build. Unit: a page and the public file `/Guide/INDEX.html` claim `/guide`; the home page and `/index.html` claim `/`; a page `/images` and the public file `/images/logo.png` are no duplicate; two copies in `de` of two duplicate pages give no duplicate of their own; a copy and a public file are a duplicate.
- **AC-002:** In the site `duplicate-paths`, each duplicate path has one error, and the names in it are sorted. The page `content/en/links.md` links to `/setup`, `/api/shop/create-payment` and `/images`: the build lists `The link '/setup' leads to no page.` and the same for `/api/shop/create-payment`, because no page claiming a duplicate path is built, and no error for `/images`, which is built next to the folder `public/images`. Unit: the copies of a left-out page are left out too; a copy that claims the path of a file in `public` is left out while its page in the default language is kept; two APIs with the same spec file each keep the copies of their own operations.
- **AC-003:** The existing test "the preview reports each problem once, when it starts and after a change" lists the problems of `expected.txt` of the site `errors`, also its duplicate pages with the new error.
