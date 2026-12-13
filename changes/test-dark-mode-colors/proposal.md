# Dark mode color tests

## Description
As a Mordoc contributor, I want each browser test to run once, and one test to check that every component shows its dark mode colors, so that the tests are faster and a component that ignores dark mode is found.

## Why
- Every browser test runs twice, in light and dark mode, but only 3 of the 70 tests check anything that differs between the themes.
- No test finds a component with fixed colors, which stays light in dark mode.

## What
- All browser tests run once, in light mode.
- A new test checks, on every page of the components example site, that each text changes its colors in dark mode.
