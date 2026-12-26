# timer-layout Specification

## Purpose

Defines the shared visual spacing of timer readouts, round-status labels, and controls across the available timer modes.

## Requirements

### Requirement: Center round-timer readouts in the viewport
Intervals and Tabata SHALL center the combined round-status and timer readout vertically in the viewport, with equal space above the round status and below the timer.

#### Scenario: Balance round-timer whitespace
- **WHEN** Intervals or Tabata is displayed
- **THEN** the space from the viewport top to the round-status label equals the space from the timer readout to the viewport bottom

### Requirement: Keep controls usable around a centered readout
The settings control and timer controls SHALL remain visible and usable while the centered readout is displayed.

#### Scenario: Keep controls usable around a centered readout
- **WHEN** Intervals or Tabata is displayed at a supported viewport size
- **THEN** the settings control and timer controls remain visible and usable without overlapping the round-status or timer readout

### Requirement: Keep round status close to the timer readout
Intervals and Tabata SHALL display the round-status label immediately above the timer readout with a visibly tighter gap than the surrounding layout spacing.

#### Scenario: Display round status with its timer
- **WHEN** Intervals or Tabata displays round progress
- **THEN** the round-status label remains above the timer readout and is visually closer to it than the other timer sections are to the controls
