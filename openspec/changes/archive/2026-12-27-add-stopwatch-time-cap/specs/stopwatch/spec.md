# Spec Delta

## MODIFIED Requirements

### Requirement: Control stopwatch timing
The stopwatch SHALL allow the user to start or resume timing, stop timing without clearing elapsed time, and reset elapsed time to zero. Starting a new timing attempt from zero SHALL begin a fixed 10-second countdown; starting after pausing SHALL resume immediately without another countdown. When a configured time cap is reached, the stopwatch SHALL stop at the cap.

#### Scenario: Start timing
- **WHEN** the user activates Start while the stopwatch is at zero and stopped
- **THEN** the stopwatch displays a 10-second startup countdown before elapsed timing begins

#### Scenario: Stop and resume timing
- **WHEN** the user activates Stop while the stopwatch is running and later activates Start
- **THEN** the stopwatch pauses at its elapsed time and resumes from that time without counting the paused interval or repeating the startup countdown

#### Scenario: Reset timing
- **WHEN** the user activates Reset
- **THEN** the stopwatch stops and displays 00:00

#### Scenario: Stop at the configured cap
- **WHEN** the running stopwatch reaches its configured time cap
- **THEN** timing stops and the elapsed-time display remains at the cap until the user resets the stopwatch

## ADDED Requirements

### Requirement: Configure a stopwatch time cap
The stopwatch SHALL let the user set a maximum elapsed duration in minutes and seconds. The cap SHALL default to disabled and changes SHALL apply to the next timing attempt started from zero, not alter a running or paused attempt.

#### Scenario: Set a time cap
- **WHEN** the user enters a valid minutes-and-seconds duration in Stopwatch Settings and applies it
- **THEN** the value is retained for the current page session and used for the next timing attempt started from zero

#### Scenario: Disable the time cap
- **WHEN** the user sets the cap to 00:00 and applies it
- **THEN** the stopwatch has no time cap for the next timing attempt started from zero

#### Scenario: Reject an invalid time cap
- **WHEN** the user applies an empty, malformed, negative, fractional, or out-of-range time value
- **THEN** the value is not accepted and the user is told to enter a valid minutes-and-seconds duration

### Requirement: Alert when the stopwatch reaches its time cap
When a time cap is enabled, the stopwatch SHALL play one audible completion cue when elapsed timing reaches the cap.

#### Scenario: Hear the time-cap alert
- **WHEN** the stopwatch reaches its configured time cap
- **THEN** one audible completion cue plays as timing stops

#### Scenario: Do not alert when no cap is enabled
- **WHEN** the stopwatch is running with its time cap disabled
- **THEN** reaching any elapsed duration does not trigger a time-cap alert or automatically stop timing
