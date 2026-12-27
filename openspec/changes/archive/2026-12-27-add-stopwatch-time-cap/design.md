# Design

## Context

See proposal.md for motivation and specs/stopwatch/spec.md for the behavior contract. The stopwatch is implemented in one `index.html`; elapsed time is derived from `Date.now()`, and startup audio uses a lazily initialized Web Audio context. The shared settings dialog currently exposes settings only for Interval and Tabata modes.

## Goals / Non-Goals

**Goals:**
- Keep the elapsed-time cap accurate across pauses and delayed display refreshes.
- Keep a configured value separate from the cap captured by an active timing attempt.
- Reuse the existing settings and audio patterns without adding dependencies.

**Non-Goals:**
- Persist the cap after the page is reloaded.
- Change the existing startup countdown or behavior when the cap is disabled.

## Decisions

1. **Add a Stopwatch section to the existing settings dialog.** Show the existing Settings button in Stopwatch mode and add a minutes-and-seconds input consistent with the duration fields used by the other modes. Parse and validate the input on Apply, allow `00:00` to disable the cap, and retain the accepted value in page state. This reuses the established dialog rather than adding a second settings surface.
2. **Snapshot the cap when a new timing attempt starts from zero.** Keep the editable setting separate from the active run's cap. A running or paused attempt retains its snapshot; applying a changed setting affects only the next attempt from zero. This avoids changing the meaning of an active session and preserves its cap when it resumes.
3. **Use elapsed-time arithmetic for stopping.** Derive stopwatch elapsed time from the accumulated duration plus the current run's wall-clock start, as the existing display does. When elapsed time reaches the snapshotted cap, clamp elapsed time to the cap and transition to a completed/stopped state. Require Reset before another attempt so Start cannot resume an already capped run.
4. **Schedule the cap alert against the Web Audio clock.** Reuse the existing scheduled-cue timeline and completion tone. For a fresh attempt, map the cap deadline to the startup-countdown deadline plus the cap duration; for a resumed attempt, schedule from the remaining capped duration. Existing Stop and Reset paths cancel future cues, while reaching the cap leaves its already-scheduled cue intact. This is more reliable than emitting a beep from the 100 ms render loop, which may be delayed or throttled.

## Risks / Trade-offs

- [Browser scheduling can delay the visual state transition while a page is backgrounded] → Derive elapsed time from timestamps and clamp to the cap on every render; use the existing screen wake lock when available. Browsers may still throttle inactive pages.
- [A suspended or unavailable Web Audio context may prevent an audible alert] → Initialize or resume audio from the existing Start gesture and reuse its current warning behavior; timer stopping remains independent of audio availability.

## Migration Plan

No migration is required. The cap starts disabled, preserving existing stopwatch behavior. Removing the settings and cap logic rolls back the feature without affecting other timer modes.
