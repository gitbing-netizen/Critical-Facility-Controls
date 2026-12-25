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

### Handover
If the lead's StartFailAlm sets, staging stops requesting it and
requests the next unit without an alarm.

### All units faulted
If every unit is alarmed, LeadUnit is 0, no requests are issued, and
AllFaulted is set.

### Recovery
When a unit's alarm is reset, it rejoins the lineup. Unit 1 is preferred
whenever it is healthy.

## Known limitations
- Staging does not send stop commands, so a unit that is running stays
  latched on after the lead changes. Two units can run at once after a
  reset. Planned fix: drive each unit's StopCmd from a negated ReqN.
- Fixed unit priority, with no lead rotation.
- Staging responds to alarms only, not to a unit failing after it has
  started running.
- No Hand/Off/Auto mode, alarm timestamps, or priorities.
