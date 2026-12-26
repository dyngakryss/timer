# Design

## Context

See proposal.md for the motivation and specs/interval-timer/spec.md and specs/tabata-timer/spec.md for the behavior contract. The timer is a single static page with inline JavaScript. Interval and Tabata phases use `Date.now()` deadlines advanced by `render()` on a 100 ms interval; startup sounds use a lazily created Web Audio context initialized from the Start gesture.

## Goals / Non-Goals

**Goals:**
- Keep the wall-clock phase deadlines as the source of timer display and progression while scheduling boundary audio independently on the Web Audio clock.
- Make scheduled sounds cancellable and safely replaceable when the active phase timeline changes.
- Preserve existing startup countdown and session-start sounds.

**Non-Goals:**
- Change timer displays, phase progression, startup countdown behavior, or add dependencies.
- Add user-facing audio controls or non-audio alerts.

## Decisions

1. **Map phase deadlines to the audio clock and schedule cues in advance.** For each boundary, derive an audio start time from the deadline's remaining wall-clock offset and `audioContext.currentTime`, then schedule oscillator nodes with future start times. Build the cue timeline from the known session durations and current deadline, including the final completion cue. This avoids dependence on background-throttled render callbacks. An alternative is to play sounds from phase updates in `render()`; that retains the existing late/skipped-cue problem.
2. **Track scheduled cue nodes as one replaceable timeline.** Keep references to future cue oscillators, remove them when they end, and stop/clear them before rebuilding the timeline. Stop, reset, and mode changes cancel the pending timeline. On resume, rebuild from the saved remaining duration of the active phase and its phase identity, so elapsed boundaries are not replayed. Scheduling is performed only after the audio context is running; if resuming the context is asynchronous, guard the deferred scheduling against a later pause/reset so stale cues are not installed.
3. **Use a stable cue identity-to-tone mapping.** Assign separate tone patterns to Interval round transitions, Tabata work-to-rest, Tabata rest-to-work, and session completion. Reuse the existing Web Audio oscillator/gain envelope approach; leave startup countdown and session-start cue paths intact. This keeps the new cue types recognizable without adding assets or dependencies.
4. **Preserve user-gesture audio initialization.** Continue creating/resuming the audio context from Start. Do not initialize audio on page load or from a background timer. Browsers that lack Web Audio or keep the context suspended retain existing warning/failure behavior and cannot guarantee audible cues.

## Risks / Trade-offs

- [A very large configured round count creates many scheduled oscillator nodes] → Keep the existing valid configuration range unchanged for compatibility; schedule only finite cue timelines for the current session and release node references as cues end or are cancelled.
- [The browser suspends the audio context while the page is backgrounded or the device is locked] → Schedule while the context is running and document that cue precision depends on the browser keeping Web Audio active; timer display and progression remain based on wall-clock deadlines.
- [A timer pause races with asynchronous audio-context resume] → Associate deferred scheduling with the latest session/timeline generation and discard it if the timer is no longer in the state for which it was requested.

## Migration Plan

No data migration or deployment step is required. Rollback consists of removing the scheduling and cancellation logic; existing startup cue behavior remains independent.

## Open Questions

- Should a future change add a mute toggle?
- Should a future change add a volume setting?
- Should a future change add voice announcements?
- Should a future change add vibration?
