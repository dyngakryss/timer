# Proposal

## Why

Users who need to limit a stopwatch session currently have to watch the display and stop timing manually. A configurable elapsed-time cap can end the run automatically and alert the user when the limit is reached.

## What Changes

- Add a stopwatch setting for a maximum elapsed duration entered as minutes and seconds; leave it disabled by default to preserve current behavior.
- Stop the stopwatch automatically at the configured elapsed-time cap and play an audible completion cue.
- Keep the configured cap for the current page session and apply changes to the next stopwatch run from zero.

## Capabilities

### New Capabilities

### Modified Capabilities
- `stopwatch`: Add time-cap configuration and automatic stop and audible alert behavior.

## Impact

- Updates the stopwatch settings dialog and timing behavior in `index.html`.
- Reuses the existing Web Audio support; no dependencies or public APIs are added.
