# Proposal

## Why

In Intervals and Tabata, the round-status and timer readout should form a vertically centered group. Equal space from the top of the viewport to the round label and from the timer to the viewport bottom will make the display feel balanced.

## What Changes

- Center the combined round-status and timer readout in the viewport for Intervals and Tabata.
- Reduce the gap between the round-status label and timer readout without changing their order or hierarchy.

## Capabilities

### New Capabilities
- `timer-layout`: Shared visual layout and spacing behavior for timer modes.

### Modified Capabilities

## Impact

- Updates shared layout styles in `index.html`.
- Adds a `timer-layout` specification for observable spacing behavior; timer logic and controls remain unchanged.
