# interval-timer Specification

## Purpose

Provides a configurable countdown timer that runs a finite sequence of timed rounds and shows users which round is in progress.

## Requirements

### Requirement: Configure interval duration and round count
The interval timer SHALL let the user configure a positive round duration with a text field labeled “Round duration (mm:ss)” and a positive whole-number total round count from the cogwheel Settings panel. The duration SHALL use minutes followed by a colon and exactly two seconds digits from 00 through 59, and SHALL be greater than zero. Initial values SHALL be one minute and one round, and applied values SHALL remain in effect for the current page session.

#### Scenario: Apply interval settings
- **WHEN** the user enters a valid duration in minutes:seconds format and a valid total round count in Settings and applies them
- **THEN** the values are used for the next interval timer start

#### Scenario: Reject invalid interval settings
- **WHEN** the user applies a malformed duration, seconds outside 00 through 59, a zero duration, or a non-positive or fractional round count
- **THEN** the invalid settings are not accepted and the user can correct them

#### Scenario: Identify the duration setting
- **WHEN** the user opens interval Settings
- **THEN** the duration is configured in one text field labeled “Round duration (mm:ss)” rather than separate minute and second fields

### Requirement: Run interval rounds with a fixed startup countdown
The interval timer SHALL count down each configured round and show round progress. A new session SHALL begin with a fixed 10-second countdown before round 1. Each next round SHALL begin immediately at full duration, and the final round SHALL stop at zero. Round status SHALL appear above the countdown at approximately 67% of its text size as “X of Y”, without a standalone large round numeral.

#### Scenario: Start an interval session
- **WHEN** the user starts a new interval session
- **THEN** the display shows the fixed 10-second startup countdown and “1 of <total>” above it at approximately 67% of the countdown text size

#### Scenario: Count down before the first round
- **WHEN** the 10-second startup countdown reaches zero
- **THEN** round 1 begins at its full configured duration

#### Scenario: Advance to the next round
- **WHEN** a round reaches zero and more configured rounds remain
- **THEN** the current round increases by one, the status above the countdown updates to “<current> of <total>”, and the next countdown begins immediately without a rest interval

#### Scenario: Complete the final round
- **WHEN** the final configured round reaches zero
- **THEN** the timer stops at zero and the status above the countdown shows “<total> of <total>” without additional text

#### Scenario: Keep round information accessible
- **WHEN** an interval round or its startup countdown is displayed
- **THEN** only the current and total values in “<current> of <total>” format appear above the countdown, the separate large round numeral is absent, and the status remains accessible to assistive technology

### Requirement: Pause, resume, and reset interval timing
The interval timer SHALL let the user cancel a startup countdown, pause a round without losing its remaining time or round progress, resume a paused round without repeating the startup countdown, and reset the session without changing its configured duration or round count.

#### Scenario: Stop during the startup countdown
- **WHEN** the user activates Stop during the interval startup countdown
- **THEN** the countdown is cancelled, the interval session remains unstarted at the configured round duration with round progress cleared, and Start is available to begin again

#### Scenario: Start again after cancelling the countdown
- **WHEN** the user starts an interval session after cancelling its startup countdown
- **THEN** a fresh 10-second startup countdown begins

#### Scenario: Pause and resume a round
- **WHEN** the user stops the interval timer during a round and later starts it again
- **THEN** the countdown resumes from the remaining time in that round without advancing the round during the pause or repeating the startup countdown

#### Scenario: Reset during the startup countdown
- **WHEN** the user activates Reset during the interval startup countdown
- **THEN** the countdown is cancelled, round progress clears, the display returns to the configured round duration, and the next start uses a fresh 10-second countdown

#### Scenario: Reset an interval session
- **WHEN** the user resets an interval session
- **THEN** timing stops, round progress clears, the display returns to the configured round duration, and the configured duration and round count remain available for the next session

### Requirement: Present interval startup countdown in a blinking overlay
During its fixed 10-second startup countdown, the interval timer SHALL show a centered overlay above its interface with only the remaining whole-second number from 10 through 1. The number SHALL be large and bold, the surrounding interface SHALL be subdued, and existing timer controls and round status SHALL remain available.

#### Scenario: Show the interval countdown overlay
- **WHEN** a new interval startup countdown begins
- **THEN** a centered overlay displays only the remaining number from 10 through 1 in large, bold type over a subdued interface

#### Scenario: Blink between interval countdown numbers
- **WHEN** the displayed whole-second value advances during the startup countdown
- **THEN** the current number briefly fades or disappears before the next number appears

#### Scenario: Cancel the interval countdown from the overlay
- **WHEN** the user activates Stop or Reset while the overlay is shown
- **THEN** the countdown is cancelled according to the existing interval timer behavior and the round-status information remains outside the overlay

### Requirement: Provide audible cues for interval startup
The interval timer SHALL play one short beep when each of 3, 2, and 1 seconds remains in the startup countdown, then play a 0.9-second beep that is slightly louder and lower-pitched when round 1 begins.

#### Scenario: Hear final countdown cues
- **WHEN** the startup countdown displays 3, 2, and 1 seconds remaining
- **THEN** one short beep plays at each displayed value

#### Scenario: Hear the interval start cue
- **WHEN** the startup countdown completes and round 1 begins
- **THEN** one 0.9-second beep plays at a slightly lower pitch and slightly louder than the short countdown beeps

### Requirement: Show the team logo as an interval timer watermark
The interval timer interface SHALL display the Spånga handball logo as a subtle background watermark while keeping the timer readout, round status, and controls clearly legible and usable.

#### Scenario: View the interval timer
- **WHEN** the interval timer is displayed before, during, or after a session, including its startup countdown
- **THEN** the logo appears behind the timer interface without obscuring its readout, round status, or controls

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
