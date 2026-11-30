# Prepare the links of the API pages: QA Plan

**Change:** `feat-prepare-api-links`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Build tests in `test/build/validation.test.ts` build a test site in `test/build/` with the Mordoc command line, and check the built files or the printed problems.
- Unit tests in `test/build/content-links.test.ts` call `prepareContentLink`, and in `test/build/api-paths.test.ts` `apiRoutePrefix`, `operationRoutePath`, `validateEntryNames` and `validateOperationId`, for the rules and edge cases.
- The test site `links` builds without errors, and has an API with the id `Shop`, an enrichment file and a spec description with links.
- The test site `errors` lists every error of FR-004 in `expected.txt`.
- The new test site `api-names` has an id, a route prefix and an `operationId` that break the rules of FR-007.
- `npm test` runs Biome, the build tests and the browser tests; every existing test keeps passing.

## Test Coverage
- **AC-001:** The site `links`, with the id `Shop` and the languages `en` and `pt-BR`, builds `dist/api/shop/list-items/index.html` and `dist/pt-br/api/shop/list-items/index.html`. Unit: `apiRoutePrefix` gives `/api/shop` for the id `Shop`, and `/reference/payments` for the route prefix `/Reference/Payments/`.
- **AC-002:** In the site `links`, the API page `/api/shop/list-items` has `href="/guide/image_sizes"` for the link `/Guide/Image_Sizes` in the enrichment file, and for the same link in the description of the parameter `size` in the spec.
- **AC-003:** In the site `links`, the link `/API/Shop/List-Items` gives `href="/api/shop/list-items"` on the page `/links` and on the API page. Unit: `prepareContentLink('/API/Shop/List-Items')` gives `/api/shop/list-items`, and `/DE/API/Shop/List-Items` gives `/de/api/shop/list-items`.
- **AC-004:** The site `errors` lists `api/enrichment/shop/operations/listItems.md:7  error  The link '/old-page' leads to no page.`; for the description of the parameter `limit` in the spec, `api/specs/shop.yaml  error  operation listItems, parameter limit: The link 'guide' must start with a slash, …` and `api/specs/shop.yaml  critical  operation listItems, parameter limit: Undefined tag: 'banner'`; and for the field `name` of the schema `Item`, which `listItems` and `getItem` share, once: `api/specs/shop.yaml  error  schema Item, field name: The link '/Old-Item' leads to no page.`
- **AC-005:** The site `errors` lists `content/en/broken-links.md:9  error  The link '/api/shop/old-operation' leads to no page.` Unit: `prepareContentLink('/api/shop/old-operation')` gives the problem that it leads to no page, and a link to the route prefix `/api/shop` without a page there too.
- **AC-006:** The site `errors` lists `config/navigation/sidenav.yaml  error  The link '/api/shop/old-operation' leads to no page.` once, and no `API reference build failed` line.
- **AC-007:** The existing test "the preview reports each problem once, when it starts and after a change" lists the problems of `expected.txt` of the site `errors`, also those of AC-004 to AC-006.
- **AC-008:** The site `api-names` stops the build, and the output names `config/api.yaml` with the id `_shop`, `config/api.yaml` with the route prefix `/my api`, and the spec file with the `operationId` `支払い作成`. Unit: the ids `shop` and `Shop_2` and the route prefixes `/` and `/Reference/payments-v2` are right, and `_shop`, `shöp`, `/my api`, `/../x` and `/a//b` are errors; the `operationId`s `createPayment`, `payments.create`, `get_item-2` and `2fa` are right, and `支払い作成`, `größe`, `__`, `.hidden` and `create payment` are errors.
