# Prepare the links of the API pages: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- `runStages` in `src/core/pipeline.ts` runs in this order: `loadContent`, which prepares the content files; `prepareApiFiles`, which prepares the API files; `LinkTargets`; the links in the configuration; the pages; then `runApiStages`.
- `ContentEntry` in `src/types/content.ts` has no `slug` field: it held the file name in its own letter case, and nothing read it.
- `prepareApiFiles` in `src/core/openapi/index.ts` gives `PreparedApis`: the `Diagnostics` of the API stages, the loaded specs, the collected operations of each spec, and the path of each API page in every language.
- `runApiStages` gets `PreparedApis` and `LinkTargets`, and builds the API pages from the specs and operations in it.
- **FR-001:**
  - `src/core/openapi/slug.ts` becomes `src/core/openapi/api-paths.ts`, which holds the functions for the paths of the API pages and the checks of the names they are made of; `humanizeKey` moves to `examples.ts`, its only user.
  - `apiRoutePrefix` in `api-paths.ts` gives the route prefix of a registry entry in lowercase: the id `Shop` gives `/api/shop`, and `/Reference/Payments` gives `/reference/payments`.
  - `languagePrefix` in `src/core/content/loader.ts` is exported, and `buildOperationViews` uses it for the language at the start of the path of an API page.
  - `operationRoutePath` in `api-paths.ts` gives the path of an operation from its route prefix and `operationId`, with the camelCase `operationId` in words: `createPayment` gives `create-payment`.
  - `collectOperations` gives each operation its `routePath` with `operationRoutePath`, which `prepareApiFiles` and `buildOperationView`, formerly `buildOne`, use.
- **FR-002:**
  - `parseApiDocs` puts `LinkTargets` in the variables of the Markdoc config of the enrichment files.
  - `buildOperationViews` puts `LinkTargets` in the variables of the Markdoc config of the spec descriptions.
  - `ResolvedSpec` has `filePath`, the absolute path of its spec file.
  - The renderer of `makeMarkdownRenderer` gets the place of a description, such as `operation createPayment` or `schema Payment, field amount`, and validates each description at each place once, with `ContentValidator`, before it transforms it.
  - `ContentValidator` has `validateSpecDescription`, which adds each problem of a description to the report with the spec file, no line, and the place before the message.
  - `link-attributes.ts` has no exception for a config without `LinkTargets`.
- **FR-003:**
  - `LinkTargets.pagePaths` also holds the paths of the API pages from `PreparedApis`.
  - `LinkTargets` has no `apiPrefixes`, and `findApiPrefixes` in `pipeline.ts` is removed.
  - `prepareContentLink` in `src/core/content/content-links.ts` has no exception for API paths, and `isApiPath` is removed.
- **FR-004:**
  - The errors are the errors of `prepareContentLink`, through the `validate` of the link node, the link tag, the button and the card.
- **FR-005:**
  - `applyApiNavigation` in `src/core/openapi/nav-check.ts` only turns `operation:` into the path of its page and warns about operations without an entry in the navigation; its check of paths under an API prefix is removed.
- **FR-006:**
  - The errors of FR-004 go into the `BuildReport` of the run, like the errors of the pages.
  - The preview runs the whole pipeline again after a file in `api/` or `config/api.yaml` is saved, as it does today.
- **FR-007:**
  - `src/core/names.ts` holds the rules for names in one place: `isValidName` for the names of pages and folders, the id and each part of a route prefix, `isValidOperationId` for an `operationId`, which may also have `.`, and `NAME_RULE` and `OPERATION_ID_RULE`, the rules as sentences for the error messages. `content-files.ts` and `api-paths.ts` import them.
  - `validateEntryNames` in `api-paths.ts` records an error in `Diagnostics` for an id, or a part of a route prefix, for which `isValidName` is false; `prepareApiFiles` loads no spec for that API.
  - `validateOperationId` in `api-paths.ts` records an error in `Diagnostics` for an `operationId` for which `isValidOperationId` is false; `collectOperations` in `build-operation-views.ts` skips that operation.
  - `registry-loader.ts` no longer checks the characters of the id.

## Decisions
- **D-001:** The API files are prepared right after the content files, because a link can only be checked when the paths of all pages, also the API pages, are known. Rejected: checking the links to API pages after the API stages, which needs a second pass over every page.
- **D-002:** The operations of a spec are collected once, in `prepareApiFiles`, because collecting reports duplicate and wrong `operationId`s, and a second collection would report them twice. Rejected: collecting again in `buildOperationViews`.
- **D-003:** `prepareApiFiles` records its problems in the `Diagnostics` of the API stages, which `runApiStages` reports at the end, as today. Then a spec that can't be loaded doesn't stop the pages from being checked. Rejected: throwing in `prepareApiFiles`, which hides the problems of the pages.
- **D-004:** The paths of the API pages are in `LinkTargets.pagePaths`, because an API page is a page that a link leads to. Rejected: a separate list of API page paths.
- **D-005:** A spec description is validated by Markdoc as a whole, like an enrichment file, because a link is only one node and Markdoc already validates them all. Rejected: reporting only the link problems, which hides the other problems of the description.
- **D-006:** An error in a spec description names the spec file without a line, because the description is parsed on its own, so Markdoc counts the lines from the start of the description, not of the spec file. Rejected: the line within the description, which points at the wrong line of the spec file.
- **D-007:** The id and the parts of the route prefix use the rule for the names of pages, through `isValidName`, because they become parts of a path, as the names of pages do. Rejected: a rule of their own.
