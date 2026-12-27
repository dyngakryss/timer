# Tasks

## 1. Stopwatch Time-Cap Settings

- [x] 1.1 Expose Stopwatch Settings and add a minutes-and-seconds cap field; verify the field opens with the current value and `00:00` disables the cap.
- [x] 1.2 Validate and apply cap values for future attempts only; verify valid values are retained for the page session and empty, malformed, negative, fractional, and invalid-second values are rejected without replacing the prior setting.

## 2. Capped Stopwatch Timing

- [x] 2.1 Snapshot the cap for each attempt, preserve it across pause/resume, and stop at the cap with the display clamped there; verify startup countdown time is excluded and Reset permits a fresh attempt.
- [x] 2.2 Handle the capped completion state in stopwatch controls and mode/timer lifecycle; verify a capped attempt cannot resume past the limit and existing unlimited stopwatch behavior remains unchanged.

## 3. Audible Cap Alert

- [x] 3.1 Schedule one completion cue at the cap deadline using the existing audio timeline; verify the cue occurs after the startup countdown plus the capped elapsed duration.
- [x] 3.2 Cancel or rebuild pending cap cues on Stop, Reset, and resume; verify a paused interval is excluded and no stale or duplicate alert plays.

## 4. Integration Verification

- [x] 4.1 Verify the cap settings and timing behavior in a browser, including disabled cap, invalid input, pause/resume, reset, and cap completion; confirm Interval and Tabata settings and cues are unaffected.
- [x] 4.2 Run `openspec validate add-stopwatch-time-cap --strict` and resolve any artifact validation errors.
