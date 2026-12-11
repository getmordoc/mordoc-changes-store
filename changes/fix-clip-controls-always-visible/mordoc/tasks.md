# Clip controls always visible: Tasks

**Change:** `fix-clip-controls-always-visible`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [ ] **T-001 (FR-002, FR-003): Test that the pause button hides, and see the tests fail without the fix**

  Add the browser tests of AC-001 and AC-002 in `qa.md`, with Playwright's fake clock. Run them on the code before the fix, and record that each one fails.

- [ ] **T-002 (FR-001, FR-002, FR-003): Hide the pause button while the clip plays and the mouse rests**

  While the clip plays, the pause button fades out 2 seconds after the mouse last moved over the clip, and right away when the mouse leaves the clip. It shows again when the mouse moves over the clip, and while the mouse rests on it. A paused clip always shows its play button. The timer stops when the clip leaves the page. The tests of T-001 pass.

- [ ] **T-003 (FR-004, FR-005): Show the button while it has keyboard focus**

  The button shows while it has keyboard focus, but not when the focus comes from a mouse click. A hidden button stays in the tab order, keeps its name and stays clickable.

- [ ] **T-004 (FR-001, FR-004, FR-005): Test the paused clip, keyboard focus and pausing a hidden button's clip**

  Add the browser tests of AC-003, AC-004 and AC-005 in `qa.md`. Run `npm test`, and do the manual check in `qa.md`.
