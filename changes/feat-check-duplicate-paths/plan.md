# Check duplicate paths: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- `loadContent` in `src/core/content/loader.ts` becomes `prepareContentPages`, and `prepareApiFiles` in `src/core/openapi/index.ts` becomes `prepareApiPages`, because both turn files into pages with a path; the functions they call keep their names: `findContentFiles`, `prepareContentFiles`, `validateEntryNames`, `loadApiSpecs` and `collectOperations`.
- `runStages` in `src/core/pipeline.ts` runs in this order: `prepareContentPages`, `prepareApiPages`, `findPublicFiles`, `checkDuplicatePaths`, `LinkTargets`, the links in the configuration, the pages, then `runApiStages`.
- `src/core/duplicate-paths.ts` has `findDuplicatePaths(contentPages, apiPages, publicFiles)`, which gives the duplicate paths, and `checkDuplicatePaths(contentPages, apiPages, publicFiles, report)`, which adds their errors to the report and gives the content pages and API pages that are built.
- `ContentEntry` in `src/types/content.ts` becomes `ContentPage`, the counterpart of `ApiPage`, and has `shownPath`, its file as the author sees it, such as `content/en/guide.md`, like `ResolvedSpec.shownPath`.
- `prepareContentFile` in `src/core/content/content-files.ts` gives the `ContentPage` of a file without an error, so `PreparedContentFile` holds the page and `prepareContentFiles` gives the pages: one file makes one page, as one spec file makes the pages of its operations. `buildEntry` in `loader.ts` is removed, and so are the fields `segments` and `isIndex` of a content page, which nothing reads, and `pagesRouteSignature` in `pipeline.ts`, which nothing calls.
- `src/core/names.ts` becomes `src/core/page-paths.ts`, with the rules for page paths that pages and API pages share: the name rules, and `prependLanguage`, which puts the language in front of the path of a page, such as `/pt-br/guide`. It replaces `languagePrefix` in `loader.ts`, so the API code no longer imports from the content code.
- An API page is an `ApiPage` in `src/types/api.ts`: its path, its language, whether it is a copy in another language, the id of its API, its spec file as shown and its `operationId`. The API id and the `operationId` tell which copies go with a page, because two APIs may use the same spec file.
- **FR-001:**
  - `findDuplicatePaths` compares the paths in lowercase.
  - A content page claims its `routePath`, an API page its path, and a file in `public` its own path and, for a file named `index.html`, the path of its folder: `/guide/index.html` claims `/guide/index.html` and `/guide`.
  - A content page that shows the default-language page (`isFallback`) and an API page in another language are copies of their page in the default language.
  - `findDuplicatePaths` gives a path only when at least one of the things that claim it is not a copy.
- **FR-002:**
  - A duplicate is the path and the names of everything that claims it, sorted: a content page as its file relative to the project, such as `content/en/guide.md`; an API page as `api/specs/shop.yaml operation createPayment`; a file in `public` as `public/guide/index.html`.
  - `checkDuplicatePaths` adds one error for each duplicate, without a file: `These get the same path '/guide' when letter case is ignored: content/en/guide.md, public/guide/index.html.`
- **FR-003:**
  - `checkDuplicatePaths` leaves out every content page and API page that claims a duplicate path, and every copy of a page that it leaves out.
  - `runStages` builds `LinkTargets`, the pages and the API pages from the content pages and API pages that `checkDuplicatePaths` gives.
  - `prepareApiPages` gives `apiPages` instead of `pagePaths`, and `buildOperationViews` builds only the views whose path is in the API pages it gets.
  - `prepareContentFiles` in `src/core/content/content-files.ts` no longer checks duplicates: `validateUniquePaths` and `lowercasePath` are removed, and every `.md` file with a right name becomes a page entry.
  - `checkRouteCollisions` in `src/core/openapi/nav-check.ts` is removed.
  - `applyApiNavigation` gives one error for an `operation:` entry without a page, which says that no spec declares the operation or that its path is a duplicate.
  - `runApiStages` warns about an enrichment file for an operation that no spec has, from the collected operations, so an operation that isn't built gives no such warning.
- **FR-004:**
  - The errors go into the `BuildReport` of the run, like the errors of the pages.
  - The preview runs the whole pipeline again after a page or a file in `api/` is added, renamed or removed, as it does today.

## Decisions
- **D-001:** One check after all paths are made, because a page, an API page and a file in `public` can only be compared when all three are known, and one check gives one form of error. Rejected: checking pages in `prepareContentFiles` and API pages in `prepareApiPages`, which keeps two checks and two forms.
- **D-002:** `findDuplicatePaths` only finds, and `checkDuplicatePaths` reports and leaves out, because then the rule can be tested with many cases without a report. Rejected: one function that does both.
- **D-003:** A copy in another language follows its page in the default language: it is left out when that page is, and gives an error only when something that is not a copy claims its path too, because every page in another language has a page at the same path in the default language, so the same duplicate would otherwise be reported once for each language. Rejected: reporting every path in every language.
- **D-004:** A file in `public` is never left out, because Mordoc copies `public` as it is and never changes the author's files. Rejected: leaving out the file, which needs a change to how `public` is copied.
- **D-005:** The paths are compared in lowercase, also the files in `public`, because a host that ignores letter case serves `/Guide` and `/guide` from one place. Rejected: comparing the files in `public` in their own letter case.
