# Spec Delta

## ADDED Requirements

### Requirement: Provide scheduled audible cues for Tabata boundaries
The Tabata timer SHALL play a distinct audible cue at each work-to-rest and rest-to-work transition, and a different cue when the session completes. Each cue SHALL occur at its phase boundary, within approximately 50 ms when browser timers are throttled and the audio context remains active.

#### Scenario: Cue the work-to-rest transition while the page is backgrounded
- **WHEN** a Tabata work period ends while the page's render timer is throttled
- **THEN** a work-to-rest cue plays at that boundary, within approximately 50 ms

#### Scenario: Cue the rest-to-work transition
- **WHEN** a Tabata rest period ends and another work period follows
- **THEN** a rest-to-work cue distinct from the work-to-rest cue plays at that boundary

#### Scenario: Cue Tabata session completion
- **WHEN** the final rest period reaches its boundary
- **THEN** a session-complete cue distinct from the phase-transition cues plays at that boundary

### Requirement: Schedule and cancel upcoming Tabata cues
The Tabata timer SHALL schedule all upcoming work-to-rest, rest-to-work, and session-completion cues against their known boundaries when a session starts or resumes, and SHALL cancel pending cues when the session is stopped, reset, or switched to another mode. Resuming SHALL schedule cues from the remaining time in the current phase without replaying cues for elapsed boundaries.

#### Scenario: Pause and resume a Tabata phase
- **WHEN** the user stops the timer during a work or rest period and later resumes it
- **THEN** pending cues are cancelled on stop and the remaining phase and later boundary cues are rescheduled from that phase's remaining time

#### Scenario: Reset or change mode during a Tabata session
- **WHEN** the user resets the Tabata timer or switches to another mode
- **THEN** no previously scheduled Tabata cue remains pending

#### Scenario: Preserve Tabata startup countdown cues
- **WHEN** a Tabata session runs its existing startup countdown
- **THEN** its existing countdown beeps remain available and boundary cues do not replace or duplicate them
