# Tasks

## 1. Web Audio cue scheduling

- [x] 1.1 Add distinct cue definitions and a cancellable future-audio scheduler in `index.html`; verify scheduled starts map to their expected audio-clock times and cancellation prevents pending oscillators from sounding.

## 2. Timer mode integration

- [x] 2.1 Schedule Interval round-transition and completion cues from the startup countdown deadline and resumed round's remaining time, and cancel them on stop, reset, and mode change; verify one-round and multi-round sessions plus pause/resume do not omit or replay cues.
- [x] 2.2 Schedule Tabata work-to-rest, rest-to-work, and completion cues from the startup countdown deadline and resumed phase's remaining time, and cancel them on stop, reset, and mode change; verify pause/resume in both phases and that the final rest ends with completion rather than another work cue.

## 3. Background timing verification

- [x] 3.1 Run Interval and Tabata with the page backgrounded and render timers throttled to once per second; verify every phase, round, and completion cue is within approximately 50 ms of its boundary and existing startup countdown beeps remain intact.
