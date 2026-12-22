# Sequence of Operations: Pump Start/Stop

## Start
When StartPB is pressed, STOPPB is not active, and FailToStart is not
active, PumpRun turns on and latches.

## Stop
When STOPPB is active, PumpRun turns off and stays off until the next
valid start.

## Fail-to-start detection
While PumpRun is on and PumpFB is not true, timer tFail counts. If PumpFB
does not become true within 5 seconds, FailToStart is set.

## Trip
When FailToStart is set, PumpRun is removed and the pump cannot be
restarted. The timer resets because PumpRun is off.

## Alarm latch and reset
FailToStart stays on after the timer resets. It clears only when ResetPB
is pressed. The pump may be restarted after the reset.

## Known limitations (planned next)
- No Hand/Off/Auto mode
- No standby pump takeover
- No alarm timestamp or priority
