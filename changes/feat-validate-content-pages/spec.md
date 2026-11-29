# Validate content pages: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** The author sees an error, with the file, when the name of a page or of its folder in `content` isn't allowed, such as `C#.md`, `My Page.md`, `_intro.md` or `Guide.MD`.
- **AC-002:** The author sees an error, with all the files, when two pages in one language get the same path, such as `Image.md` and `image.md`, or `setup.md` and `setup/index.md`.
- **AC-003:** The author sees an error, with the file, when a page in another language has no page in the default language with the same path, such as `content/de/anleitung.md` without `content/en/anleitung.md`.
- **AC-004:** The reader never gets a page built from a hidden file or folder, such as `content/en/.obsidian/notes.md`.
- **AC-005:** The author sees the same errors in the preview as in the build, the preview keeps running, and it shows no page for a file with an error.

## Functional Requirements

### FR-001: Names of pages and folders
The name of a page without `.md`, and the name of each folder it is in below the language folder, contain only the letters `a-z` and `A-Z`, the digits `0-9`, hyphens `-` and underscores `_`. They start with a letter or a digit. Any other name gives an error.

- Allowed: `getting-started.md`, `Image_Sizes.md`, `2024-release.md`, `index.md`.
- Not allowed: `C#.md`, `My Page.md`, `café.md`, `-draft.md`, `_intro.md`.
- The rule is for the names below the language folder: in `content/pt-BR/guide/setup.md` it checks `guide` and `setup`.
- A file that ends in `.md` in another letter case, such as `Guide.MD`, `Guide.Md` or `Guide.mD`, gives an error that asks to rename it to `Guide.md`.

### FR-002: Hidden files and folders
Mordoc skips every file and folder in `content` whose name starts with a dot, such as `.draft.md` or `.obsidian/`. It doesn't build them as pages and doesn't check their names.

### FR-003: The same path in one language
Two pages in one language have the same path when their paths are equal in lowercase. Mordoc gives an error that names all the files with that path.

- `Image.md` and `image.md` in one folder have the same path.
- `Guide/a.md` and `guide/a.md` have the same path.
- `setup.md` and `setup/index.md` have the same path.
- A page next to a folder with the same name is fine: `setup.md` and `setup/install.md` get `/setup` and `/setup/install`.
- Pages in two languages never have the same path: `content/en/guide.md` and `content/de/guide.md` are fine.
- The paths of pages stay as they are: `Guide.md` still gets `/Guide`.

### FR-004: Translated pages
A page in a language other than the default needs a page in the default language with exactly the same path below the language folder, in the same letter case. Otherwise Mordoc gives an error with the file.

- `content/de/Image.md` needs `content/en/Image.md`; `content/en/image.md` isn't the same page.
- A page in the default language without a translation is fine. The other language shows the page of the default language, as it does today.

### FR-005: Errors in the build and the preview
Mordoc lists every error of FR-001, FR-003 and FR-004 in its one list of problems, together with the other problems in the content. Each error names the file and says what is wrong.

- `mordoc build` stops after the list when it has an error.
- The preview lists the same errors when it starts, and again after each file in `content` that is saved, added, renamed or removed. It keeps running.
- A file with an error of FR-001, FR-003 or FR-004 doesn't become a page, so the preview shows only its error, until the author fixes it.

## Non-Functional Requirements

### NFR-001: The same on every system
The same site gives the same errors on macOS, Linux and Windows.

## Boundaries
- Mordoc never renames or moves the author's files, because they belong to the author.

## Constraints
- It is released in Mordoc 2.2.0, together with the other parts of the lowercase paths work.

## Risks
- Authors can't build an existing site after this minor update until they rename pages, remove duplicate pages, or add the missing page in the default language. The release notes say this.
- Authors lose pages in hidden files and folders, such as `.drafts/page.md`, which are built today. The release notes say this.

## Open Issues
- None
