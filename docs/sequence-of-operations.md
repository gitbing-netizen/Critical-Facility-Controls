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
Units are checked in order: 1, 2, 3. The first unit whose alarm is not
active becomes the lead, and LeadUnit shows its number.

### Start requests
While Demand is TRUE, a start request is issued to the lead only. With
Demand FALSE, no requests are issued.

### Stop path
Every unit that is not being requested receives a stop command (StopN is
the inverse of ReqN). Stop overrides start inside FB_Equipment, so a unit
that was running as lead is shut down when:
- the lead returns to a lower-numbered unit after a reset, or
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
When a unit's alarm is reset, it rejoins the lineup. Unit 1 is preferred
whenever it is healthy.

## Known limitations
- Fixed unit priority, with no lead rotation.
- Staging responds to alarms only. It does not detect a unit that loses
  feedback after it has started running.
- Only one unit runs at a time. There is no second-stage start for high
  demand.
- No Hand/Off/Auto mode, alarm timestamps, or priorities.
  started running.
- No Hand/Off/Auto mode, alarm timestamps, or priorities.
