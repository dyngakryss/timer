# Spec Delta

## ADDED Requirements

### Requirement: Provide scheduled audible cues for Interval boundaries
The Interval timer SHALL play a distinct audible cue at each transition to a subsequent round and a different cue when the session completes. Each cue SHALL occur at its phase boundary, within approximately 50 ms when browser timers are throttled and the audio context remains active.

#### Scenario: Cue the next round while the page is backgrounded
- **WHEN** an Interval round ends with another round remaining while the page's render timer is throttled
- **THEN** a round-transition cue plays at that round boundary, within approximately 50 ms

#### Scenario: Cue Interval session completion
- **WHEN** the final Interval round reaches its boundary
- **THEN** a session-complete cue distinct from the round-transition cue plays at that boundary

### Requirement: Schedule and cancel upcoming Interval cues
The Interval timer SHALL schedule all upcoming round-transition and session-completion cues against their known boundaries when a session starts or resumes, and SHALL cancel pending cues when the session is stopped, reset, or switched to another mode. Resuming SHALL schedule cues from the remaining time in the current round without replaying cues for elapsed boundaries.

#### Scenario: Pause and resume an Interval round
- **WHEN** the user stops the timer during a round and later resumes it
- **THEN** pending cues are cancelled on stop and the remaining round and later boundary cues are rescheduled from the resumed round's remaining time

#### Scenario: Reset or change mode during an Interval session
- **WHEN** the user resets the Interval timer or switches to another mode
- **THEN** no previously scheduled Interval cue remains pending

#### Scenario: Preserve Interval startup countdown cues
- **WHEN** an Interval session runs its existing startup countdown
- **THEN** its existing countdown beeps remain available and boundary cues do not replace or duplicate them
