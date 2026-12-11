# Clip controls always visible: Specification

**Problem:** [problem.md](./problem.md)

## Acceptance Criteria
- **AC-001:** While a clip plays and the reader's mouse is not over it, the reader sees the whole video, with no pause button over it.
- **AC-002:** While a clip plays, the reader sees the pause button when they move the mouse over the clip, and it hides about 2 seconds after the mouse stops moving.
- **AC-003:** While a clip is paused, the reader always sees the play button.
- **AC-004:** A keyboard user sees the clip's button whenever it has keyboard focus, whether the clip plays or not.
- **AC-005:** A reader on a touch screen can pause a playing clip by tapping it, and then sees the play button.

## Functional Requirements

### FR-001: Showing the button while the clip is paused
While a clip is paused, including before it first plays, its play button always shows, as it does in 2.2.0.

### FR-002: Hiding the button while the clip plays
While a clip plays, its pause button hides 2 seconds after the mouse last moved over the clip. It hides right away when the mouse leaves the clip.

- The button hides by fading out over about 150 milliseconds, the time the button already uses to change its background.
- When the reader clicks Play, the button shows and then hides 2 seconds after the mouse last moved, as in FR-002.

### FR-003: Showing the button when the mouse moves
While a clip plays, its pause button shows as soon as the mouse moves over the clip, and the 2 seconds of FR-002 start again.

- While the mouse rests on the button itself, the button keeps showing, so it doesn't fade away under the pointer the reader is about to click.

### FR-004: Showing the button while it has keyboard focus
While the clip's button has keyboard focus, it shows, whether the clip plays or not. When it loses focus while the clip plays, it hides as in FR-002.

- Focus from a mouse click doesn't count: after the reader clicks Play with the mouse, the button still hides as in FR-002.

### FR-005: Pausing a hidden button's clip
While the pause button is hidden, the reader can still pause the clip: a click or tap anywhere on the video pauses it, as in 2.2.0, and a keyboard user can still reach the button with Tab and press it.

## Non-Functional Requirements

### NFR-001: Accessibility of the hidden button
A hidden pause button stays in the page's tab order and keeps its accessible name, such as "Pause: Smoke rising from a glowing volcano", so screen readers and keyboards can always reach it. This keeps clips within WCAG 2.2.2 (Pause, Stop, Hide) and 2.4.7 (Focus Visible).

## Boundaries
- The video embed (`video-embed` tag) keeps its own play button unchanged: this change is only about the `clip` tag.

## Constraints
- No special handling for readers who ask for reduced motion: the button fades the same way for them. The user decided this.
- The mouse pointer over a playing clip stays as in 2.2.0: it doesn't hide with the button. The user decided this.

## Risks
- A reader with a touch screen and a mouse, such as a laptop with a touchscreen, may tap a playing clip, which pauses it, when they meant only to see the button. This is the same as in 2.2.0, where a tap on the video also pauses it.

## Open Issues
- None
