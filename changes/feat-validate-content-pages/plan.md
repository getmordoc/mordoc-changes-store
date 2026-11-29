# Validate content pages: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- `src/core/content/content-files.ts` has two functions:
  - `findContentFiles(langDir)` finds the content files of one language.
  - `prepareContentFiles(folder)` checks each content file of one language and returns its problems as `BuildProblem`s and the files that become pages. `folder` holds the found files, the language folder, the language, the default language and `defaultFiles`, the found files of the default language.
- `loadContent` in `src/core/content/loader.ts` gets the run's `BuildReport` as a parameter, which `runStages` in `src/core/pipeline.ts` passes. For each language, the default language first, it finds the content files, prepares them, adds the problems to the report, and makes a page of each prepared file.
- `findMarkdownFiles` and `detectCollisions` are removed from `loader.ts`, because `prepareContentFiles` also finds pages with exactly the same path. The comment on `replaceTransformedPage` in `pipeline.ts` names `prepareContentFiles`.
- The checks of `loadContent` for a default language without pages and without the root `index.md` look at the found files, so a file with an error doesn't hide its error behind them.
- **FR-002:**
  - `findContentFiles(langDir)` returns the path below the language folder of every file in it, and leaves out every path with a file or folder name that starts with a dot.
- **FR-001, FR-003, FR-004:** `prepareContentFiles` calls `prepareContentFile` for each file, and then `validateUniquePaths` for the duplicates. A file with an error isn't prepared.
  - `prepareContentFile(file, folder)` checks one file in this order, and gives its errors and, without errors, its lowercase path:
    1. A file whose name ends in `.md` in another letter case, such as `Guide.MD`, gets the rename error. Other files that don't end in `.md`, such as images, are skipped without an error.
    2. The name of the page without `.md`, and each folder name, must match `^[A-Za-z0-9][A-Za-z0-9_-]*$`.
    3. In a language other than the default, the file needs exactly the same file path among `defaultFiles`, the found files of the default language.
    4. The file gets its route path in lowercase, such as `/guide/setup` for `Guide/Setup.md` and `/setup` for `setup/index.md`. It's used only to find duplicates: the page's path stays as it is.
  - `prepareContentFiles` lists an error that is already listed only once, so a folder name gets one error, also when the folder holds several pages.
  - `validateUniquePaths(filesByPath, language)` gives each lowercase path with more than one file one error, without a file, that names the path and all its files, and none of these files is prepared.
- **FR-005:**
  - The errors have these messages, with the paths relative to the project:
    - Name: `The name 'C#' may only use the letters a-z and A-Z, the digits 0-9, hyphens and underscores, and must start with a letter or a digit.`
    - Letter case of `.md`: `Rename this file to 'Guide.md': Mordoc only reads pages whose name ends in '.md'.`
    - Same path: `These pages get the same path '/setup' when letter case is ignored: content/en/Setup.md, content/en/setup/index.md.`
    - Translation: `This page has no page in the default language 'en': add content/en/anleitung.md.`
  - The preview needs no change: `runPipeline` reports in the build and the preview, and the preview already reruns it after a file in `content` is added, renamed or removed.

## Decisions
- **D-001:** One function prepares each file and checks it in one pass, and only a file without errors becomes a page, because pages are then made only from correct files. Rejected: separate checks on the files and later on the pages.
- **D-002:** Pages with the same path give one error that names all the files, because it is one mistake. Rejected: one error for each file, which lists the same mistake more than once.
- **D-003:** A folder name that isn't allowed gives one error for the folder, because one rename fixes it. Rejected: one error for each page in the folder.
- **D-004:** A translation is found by its file path, so `content/de/guide.md` isn't the translation of `content/en/guide/index.md`, because the spec asks for exactly the same path below the language folder. Rejected: comparing route paths, which pairs two different files.
