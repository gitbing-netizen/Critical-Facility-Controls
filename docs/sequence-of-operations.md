# Sequence of Operations

## Equipment block (FB_Equipment)

### Start
When StartReq is TRUE, StopCmd is not active, and StartFailAlm is not
active, RunCmd turns on and latches. It stays on after StartReq is
released.

### Stop
When StopCmd is active, RunCmd turns off. Stop overrides start, so
holding both leaves RunCmd off.

### Fail-to-start detection
While RunCmd is on and RunFB is not true, timer tStartFail counts. If
RunFB does not become true within 5 seconds, StartFailAlm is set. If
RunFB arrives in time, the timer resets and no alarm occurs.

### Trip and lockout
When StartFailAlm is set, RunCmd is removed and cannot turn on again
while the alarm is active, even if StartReq is held. The timer resets
because RunCmd is off.

### Alarm latch and reset
StartFailAlm stays on after the timer resets, and after RunFB returns.
It clears only when ResetCmd is TRUE. After a reset, the unit may start
again. If StartReq is still held when the alarm clears, RunCmd turns on
immediately.

## Lead/lag staging (FB_Staging)

### Lead selection
Staging searches the units in order (1, 2, 3, wrapping around),
starting at the preferred unit. The first unit whose alarm is not active
becomes the lead, and LeadUnit shows its number. If no unit is healthy,
LeadUnit is 0.

### Start requests
While Demand is TRUE, a start request is issued to the lead only. With
Demand FALSE, no requests are issued.

### Stop path
Every unit that is not being requested receives a stop command (StopN is
the inverse of ReqN). Stop overrides start inside FB_Equipment, so a unit
that was running is shut down when:
- the lead moves to another unit (handover, recovery, or rotation), or
- Demand is removed.
Only the requested unit runs.

### Handover
If the lead's StartFailAlm sets, staging stops requesting it and
requests the next unit without an alarm. The failed unit receives a stop
command.

### All units faulted
If every unit is alarmed, LeadUnit is 0, no requests are issued, and
AllFaulted is set.

### Recovery
When a unit's alarm is reset, it rejoins the lineup and can be selected
again.

### Lead rotation
Rotation moves the lead to the next healthy unit so run time is shared
and every unit regularly proves it can start. It is triggered two ways:
- **Manual:** a rising edge on RotateNow gives one step per press.
  Holding the input does not step again.
- **Timed:** when RotateTime is greater than zero, the lead steps each
  time the interval elapses. The interval counts only while Demand is
  TRUE and a lead exists, and it restarts when demand is removed and
  returns.
Each step advances from the current lead to the next unit in order and
skips any unit with an active alarm. If only one unit is healthy, the
lead does not change. A RotateTime of zero disables timed rotation.

## Known limitations
- Changeover is instantaneous. The outgoing unit is stopped in the same
  scan the incoming unit is started. A real plant would start the
  incoming unit, wait for its feedback, then stop the outgoing one.
- Only one unit runs at a time. There is no second-stage start for high
  demand.
- Staging responds to start-failure alarms only. It does not detect a
  unit that loses feedback after it has started running.
- No Hand/Off/Auto mode, alarm timestamps, or priorities.
