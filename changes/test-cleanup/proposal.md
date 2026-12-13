# Test cleanup

## Description
As a Mordoc contributor, I want the tests written once, in one style, so that they are easy to read and change.

## Why
- The same helpers are written twice in different test files, and the style checks use their own code instead of Playwright's checks.
- One test waits a fixed time, and some failures say only `false`.

## What
- The browser tests and the build tests test the same behavior, with shared helpers, Playwright's own checks and clear failures.
