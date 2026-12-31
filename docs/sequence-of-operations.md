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
In the simulation, Demand is combined with RunTest, so cooling is requested only while a test is running.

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

## Room model (FB_RoomModel)

### Cooling and feedback
A unit's run feedback arrives 2 s after its run command, and never if the
unit's failure switch is set. Only units with feedback provide cooling:
unit capacity times the controller output, summed over the running units.

### Temperature
Each scan, the room temperature changes by (IT load minus cooling) divided
by thermal mass, times the scan time and TimeScale. It cannot fall below
18 °C, the supply air temperature.

### Test hold
While RunTest is FALSE, the room holds its temperature, and cooling is not
requested. Writing RunTest TRUE releases the room and requests cooling in
the same scan, so every test starts from the same condition.

## Temperature control

A PI controller (PID_FIXCYCLE, KP 40, TN 60 s, no derivative) compares the
room temperature to the 24 °C setpoint. Its inputs are swapped, so the
output rises as the room warms. The output is limited to 0 to 100% and
becomes the cooling speed for the running unit. At a 30 kW load, it settles
near 60%. At 40 kW, it settles near 80%.

## Equipment failure
A running unit that loses feedback trips after 5 s. Staging stops
requesting it and requests the next healthy unit, and the temperature
loop continues with the new unit.

## High-temperature alarm (FB_TempAlarm)

Two alarm levels watch the room temperature:
- **Warning:** temperature above 25.5 °C
- **High:** temperature above 27.0 °C

Each level has its own timer. The alarm sets only if the temperature stays
above its limit continuously for the delay (3 s, real time). A brief spike
does not alarm.

Both alarms latch. They stay on after the temperature falls and clear only
when AlarmReset is TRUE. If the temperature is still above a limit when reset is applied, the alarm
clears while reset is held, and sets again as soon as reset is released.
The delay timers keep running during reset, so there is no second delay.

The delay is real time and the room model runs at TimeScale 5, so a 3 s
delay is about 15 s of room time.

## Known limitations
- Changeover is instantaneous. The outgoing unit is stopped in the same
  scan the incoming unit is started. A real plant would start the
  incoming unit, wait for its feedback, then stop the outgoing one.
- Only one unit runs at a time. There is no second-stage start for high
  demand.
- No Hand/Off/Auto mode, alarm timestamps, or priorities.
- No high-temperature alarm yet. The room has no heat loss or sensor noise.

