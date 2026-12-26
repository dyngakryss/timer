# Proposal

## Why

Interval and Tabata sessions currently provide audible startup countdown cues but no sound at their later phase or round boundaries, leaving users dependent on watching the display. Triggering boundary cues from the 100 ms render timer is also unreliable when browsers throttle background tabs or lock the screen.

## What Changes

- Add distinct audible cues for Interval round transitions and completion, and Tabata work-to-rest transitions, rest-to-work transitions, and completion.
- Schedule session boundary cues against the Web Audio clock from phase deadlines, rather than relying on render-loop timing.
- Cancel pending cues when a session is stopped, reset, or switched away from, and schedule the remaining upcoming cues again when a paused session resumes.
- Preserve the existing startup countdown beeps.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `interval-timer`: Add scheduled audible cues at round boundaries and session completion, including correct pause/resume behavior.
- `tabata-timer`: Add scheduled audible cues at work/rest boundaries and session completion, including correct pause/resume behavior.

## Impact

- `index.html`: Web Audio scheduling and timer cue lifecycle for Interval and Tabata modes.
- No dependencies or public APIs are added; the existing user-gesture audio initialization and single-page structure remain.
- Mute, volume controls, voice announcements, and vibration are out of scope.
