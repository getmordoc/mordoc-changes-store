# Validate content pages: QA Plan

**Change:** `feat-validate-content-pages`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Functional tests build the test site `test/build/errors/` with the Mordoc command line, in `test/build/validation.test.ts`. The site's `expected.txt` lists every problem the build and the preview must report, so the new mistakes are added to the site and their errors to `expected.txt`.
- A test in `test/build/content-loader.test.ts` calls `loadContent` from the built code, `dist/core/content/loader.js`, on the test site, and checks which pages it returns. It tests what the build can't show, because the build stops at the errors.
- The new test files have no space in their names, because the build test only recognizes a problem line when the file has no space. No folder has two names that differ only in letter case, such as `Image.md` and `image.md`, because macOS and Windows can't hold them.
- The existing build tests, the preview tests and the browser tests on `examples/components` must pass unchanged, apart from the new lines in `expected.txt`.
- Run `npm test`, which runs the checks, the build tests and the browser tests.

## Test Coverage
- **AC-001:** The site gets `content/en/C#.md`, `content/en/_intro.md`, `content/en/-draft.md`, `content/en/Overview.MD`, and the folder `content/en/v1.0/` with two pages. `expected.txt` has the name error for `C#`, `_intro` and `-draft`, the rename error for `Overview.MD`, and one name error for the folder `v1.0`. The allowed page `content/en/2024_Release.md` gets no error. The test of `loadContent` checks that it returns no page for the files with an error, and does return `content/en/2024_Release.md`.
- **AC-002:** The site gets `content/en/Setup.md` with `content/en/setup/index.md`, which have the same path in lowercase, and `content/en/about.md` with `content/en/about/index.md`, which have exactly the same path. `expected.txt` has one error for each pair, with both files. `content/en/setup/install.md` gets no error. The test of `loadContent` checks that it returns none of these four pages, and does return `content/en/setup/install.md`.
- **AC-003:** The site gets `content/de/anleitung.md`, which has no English page, and `content/de/Unknown-tag.md`, whose English page is `content/en/unknown-tag.md` in another letter case. `expected.txt` has one error for each. The test of `loadContent` checks that it returns no page for these two files.
- **AC-004:** The site gets `content/en/.draft.md` and `content/en/.obsidian/notes.md`, each with the undefined tag `{% hidden %}`. `expected.txt` has no problem for them. The test of `loadContent` checks that no page comes from these files.
- **AC-005:** The existing preview test compares the problems the preview prints when it starts with `expected.txt`, so it covers every new error, and checks that the preview still answers. The preview shows the pages that `loadContent` returns, so the checks of `loadContent` in AC-001 to AC-003 cover that it shows no page for a file with an error.
