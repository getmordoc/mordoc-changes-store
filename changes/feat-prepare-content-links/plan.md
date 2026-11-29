# Prepare content links: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- `src/core/public-files.ts` (new) has `findPublicFiles(projectRoot)`: the path of every file in `public`, also hidden files, in its own letter case.
- `LinkTargets` in `src/types/content.ts`: the paths of all pages, also the fallback pages, the paths of the files in `public`, such as `/images/Logo.png`, and the route prefixes of the APIs in each language. It is plain data, so it can be part of `MordocData`.
- `src/core/content/content-links.ts` (new) has:
  - `prepareContentLink(link, targets)`: gives the link as the built site uses it, or a problem. It changes nothing.
  - `prepareContentLinks(config, targets, projectRoot)`: prepares the links in the navigation, the header, the footer and the footer lines in the translations, in place, and gives the problems, with their file below `projectRoot`.
- `runStages` in `src/core/pipeline.ts` makes the `LinkTargets` after `loadContent`, keeps them in `MordocData.linkTargets`, passes them to `transformContent`, and adds the problems of `prepareContentLinks` to the report. It loads the API registry before the pages are transformed, to get the route prefixes.
- **FR-001:**
  - `buildEntry` in `src/core/content/loader.ts` makes the route path and the segments lowercase, also the language: `content/pt-BR/Guide.md` gets `/pt-br/guide`. The fallback entries get the language in lowercase too.
  - `detectCurrentLang` and `stripLangPrefix` in `src/app/lang-utils.ts` compare the language in the path without letter case, and `buildLangPrefix` gives it in lowercase.
- **FR-002, FR-003, FR-004, FR-005:** `prepareContentLink(link, targets)` handles a link in this order:
  1. A link that starts with `#` or `//`, or with a scheme such as `https:` or `mailto:`, is given back as written.
  2. A link without a slash at the start gives the problem of FR-005.
  3. The path is the part before the first `?` or `#`. A path that is a file in `public`, or that starts with the route prefix of an API, is given back as written.
  4. The path loses a slash at the end, except `/`, and becomes lowercase. The part from `?` or `#` is kept as written.
  5. A path that isn't the path of a page gives the problem of FR-004.
- **Links in pages:** the link node, the `link` tag and the `button` and `card` tags in `src/core/content/schema/` call `prepareContentLink` with the `LinkTargets`, which `transformContent` puts in the Markdoc config's variables as `linkTargets`, as it does with `slugger`:
  - their `validate` gives its problem, so Markdoc adds the file and the line;
  - their `transform` gives the link as the built site uses it.
  - A variable in a link is filled in by Markdoc before `prepareContentLink` is called.
- **Links in the configuration:**
  - `prepareContentLinks` prepares the `path` of each item in the side navigation, the top navigation and the header, and each `[text](link)` in a footer line.
  - It changes a footer line in the footer and the same line as a key in the translations in the same way, so the translation is still found, and prepares the links in the translated lines too.
  - These problems name the file of the configuration and the link, without a line, because `js-yaml` gives no lines.
- **FR-006:**
  - The problems have these messages:
    - No page: `The link '/old-page' leads to no page.`
    - No slash: `The link 'guide' must start with a slash, such as '/guide', or with 'https://' when it leads to another website.`
  - `reparsePage` gets the `LinkTargets` from `MordocData`, so a page saved in the preview is checked against the same pages.
  - The targeted update of the preview in `src/cli/vite/plugin.ts` loads the navigation, the header, the footer and the translations together after one of them is saved, calls `prepareContentLinks`, and prints its problems. On a site with an API, a saved translation file reruns the whole pipeline, as a saved navigation file already does, because the navigation needs the API stage.

## Decisions
- **D-001:** One function, `prepareContentLink`, prepares every link, because a link in a page and a link in the navigation then follow the same rules. Rejected: one check for pages and another for the configuration.
- **D-002:** Links in pages are prepared in the Markdoc schema, in `validate` and `transform`, because Markdoc gives the file and the line there, and that's where Markdoc expects a node to be checked and changed. Rejected: walking the finished pages afterwards, where the lines are gone.
- **D-003:** The `LinkTargets` go into the Markdoc config's variables, because `transformContent` already passes `slugger` that way. Rejected: a second config object next to Markdoc's.
- **D-004:** Footer lines are changed in the footer and in the translations together, because the translations find a footer line by its literal text. Rejected: lowercasing footer links in the app, which doesn't know the files in `public`.
