# Validate content pages

## Description
As a documentation author, I want Mordoc to check the pages in `content` when it builds, so that every page opens in a browser and can be reached from the navigation.

## Why
- Mordoc makes the path of a page from its file and folder names, and today it accepts any name. Some names give a page that can't be opened, such as `C#.md`: a browser opens `/C` instead of `/C#`.
- Two pages whose names differ only in letter case, such as `Image.md` and `image.md`, overwrite each other when the site is built on macOS or Windows, without a warning.
- A translated page without the same page in the default language is built, but the navigation and the language picker never lead to it.
- Hidden folders of other tools, such as `.obsidian/`, are built as pages.
- Authors find these mistakes when they build, instead of readers finding a missing page.

## What
- Mordoc checks the names of pages and of their folders, so that every page gets a path that works in a browser.
- Mordoc checks that no two pages in one language get the same path.
- Mordoc checks that every translated page has the same page in the default language.
- Mordoc skips hidden files and folders of other tools.
- Authors see these mistakes when they build and in the preview.
