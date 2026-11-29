# Prepare content links: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- `src/core/public-files.ts` has `findPublicFiles(projectRoot)`, which gives the path of every file in `public`, also hidden files, in its own letter case.
- `LinkTargets` in `src/types/content.ts` holds the paths of all pages, also the fallback pages, the paths of the files in `public`, and the route prefixes of the APIs in each language.
- `runStages` in `src/core/pipeline.ts` makes the `LinkTargets` after `loadContent`, and keeps them in `MordocData.linkTargets`.
- `runStages` loads the API registry before the pages are transformed.
- **FR-001:**
  - `buildEntry` in `src/core/content/loader.ts` gives a page its route path and segments in lowercase, also the language: `content/pt-BR/Guide.md` gets `/pt-br/guide`.
  - The fallback entries get the language in lowercase.
  - `detectCurrentLang` and `stripLangPrefix` in `src/app/lang-utils.ts` find the language in a path without letter case.
  - `buildLangPrefix` in `src/app/lang-utils.ts` gives the language in lowercase.
- **FR-002:**
  - `transformContent` puts the `LinkTargets` in the Markdoc config's variables as `linkTargets`.
  - The link node and the `link`, `button` and `card` tags in `src/core/content/schema/` prepare their link with `src/core/content/schema/link-attributes.ts`.
  - `prepareContentLinks(config, targets, projectRoot)` in `src/core/content/content-links.ts` prepares the `path` of each item in the side navigation, the top navigation and the header, and each `[text](link)` in a footer line.
  - `prepareContentLinks` changes a footer line as a key in the translations in the same way as in the footer, and prepares the links in the translated line.
- **FR-003:**
  - `prepareContentLink(link, targets)` in `src/core/content/content-links.ts` gives a link that starts with `#`, `//` or a scheme, such as `https:` or `mailto:`, as written.
  - `prepareContentLink` gives a link to a file in `public`, or under the route prefix of an API, as written.
  - `prepareContentLink` gives a content link with its path in lowercase and without a slash at the end, except `/`, and with the part from `?` or `#` as written.
  - The `transform` of each link schema writes the link that `prepareContentLink` gives.
- **FR-004:**
  - `prepareContentLink` gives the problem `The link '/old-page' leads to no page.` for a content link whose path isn't the path of a page.
  - The `validate` of each link schema gives the problem of `prepareContentLink`.
  - `prepareContentLinks` gives each problem with the file of the configuration and the link.
- **FR-005:**
  - `prepareContentLink` gives the problem `The link 'guide' must start with a slash, such as '/guide', or with 'https://' when it leads to another website.` for a link without a slash at the start.
- **FR-006:**
  - `runStages` adds the problems of `prepareContentLinks` to the report.
  - `reparsePage` gets the `LinkTargets` from `MordocData`.
  - The targeted update of the preview in `src/cli/vite/plugin.ts` loads the navigation, the header, the footer and the translations together after one of them is saved, and adds the problems of `prepareContentLinks` to its report.
  - On a site with an API, the preview reruns the whole pipeline after a file in `config/navigation/` is saved, also a translation file.

## Decisions
- **D-001:** One function, `prepareContentLink`, prepares every link, because a link in a page and a link in the navigation then follow the same rules. Rejected: one check for pages and another for the configuration.
- **D-002:** Links in pages are prepared in the Markdoc schema, in `validate` and `transform`, because Markdoc gives the file and the line there, and that's where Markdoc expects a node to be checked and changed. Rejected: walking the finished pages afterwards, where the lines are gone.
- **D-003:** The `LinkTargets` go into the Markdoc config's variables, because `transformContent` already passes `slugger` that way. Rejected: a second config object next to Markdoc's.
- **D-004:** Footer lines are changed in the footer and in the translations together, because the translations find a footer line by its literal text. Rejected: lowercasing footer links in the app, which doesn't know the files in `public`.
- **D-005:** Problems in the configuration have no line, because `js-yaml` reads the files without lines. Rejected: another YAML parser that gives lines, which is a new dependency.
- **D-006:** The preview loads the navigation, the header, the footer and the translations together, because a footer line is also a key in the translations. On a site with an API it reruns the whole pipeline instead, because the navigation needs the API stage. Rejected: loading only the saved file, which leaves the footer keys and the translations apart.
