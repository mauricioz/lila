# idle-screensaver

## ADDED Requirements

### Requirement: Resting face while the device is idle

The LCD display SHALL show the `idle` emotion of the emoji collection after
`LCD_IDLE_SCREENSAVER_TIMEOUT` seconds without activity, and only while the
device state is `kDeviceStateIdle`. The timeout SHALL default to 20 seconds
and SHALL be configurable from 5 to 600 seconds.

#### Scenario: The device rests

- **WHEN** the device is idle and the screen has not changed for the timeout
- **THEN** the face shows the `idle` emotion of the collection

#### Scenario: A conversation is running

- **WHEN** the device state is listening, speaking, notifying, upgrading or
  configuring Wi-Fi
- **THEN** the screensaver does not start and an active screensaver stops

### Requirement: Activity wakes the face up

The display SHALL treat a status update, a notification, a chat message and an
emotion as activity, and SHALL stop the screensaver when any of them happens.
The clock SHALL NOT count as activity.

#### Scenario: The clock ticks

- **WHEN** the clock updates the status line while the screensaver is running
- **THEN** the screensaver keeps running and the clock keeps updating

#### Scenario: The wake word fires

- **WHEN** the user wakes the device and the state leaves the idle state
- **THEN** the screensaver stops and the face is available for the next
  emotion

### Requirement: The previous face comes back

When the screensaver stops, the display SHALL restore the `neutral` emotion
only if the screensaver itself put the face to sleep, so an emotion that
arrived meanwhile is not overwritten.

#### Scenario: The server sends an emotion while Lila sleeps

- **WHEN** the server sets an emotion while the screensaver is running
- **THEN** that emotion stays on the screen when the screensaver stops

### Requirement: Unchanged behaviour for other boards

The screensaver SHALL only run when the emoji collection of the board provides
an `idle` emotion, and SHALL disable itself silently when it does not.

#### Scenario: Collection without an idle emotion

- **WHEN** a board whose collection has no `idle` emotion stays idle
- **THEN** the face, the status line and the log are unchanged
