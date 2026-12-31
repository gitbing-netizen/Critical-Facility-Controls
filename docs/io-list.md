# I/O List

All signals are simulated. Inputs are set by hand in CODESYS simulation
mode. In a real installation, the last column shows where each signal
would come from or go to.

## FB_Equipment (one instance per unit: Pump1, Pump2, Pump3)

| Tag | Direction | Type | Description | Real-world source or destination |
|---|---|---|---|---|
| StartReq | Input | BOOL | Request to start | Driven by FB_Staging (ReqN) |
| StopCmd | Input | BOOL | Stop, overrides start | Driven by FB_Staging (StopN), operator stop, interlocks |
| RunFB | Input | BOOL | Run feedback | Starter auxiliary contact, flow switch, or VFD status |
| ResetCmd | Input | BOOL | Clears the latched alarm | Operator reset |
| RunCmd | Output | BOOL | Run command (latched) | Motor starter or VFD run command |
| StartFailAlm | Output | BOOL | Latched fail-to-start alarm | BMS/SCADA alarm list, and FB_Staging (AlmN) |
| tStartFail | Internal | TON | 5 s run-feedback timeout | n/a |

## FB_Staging (instance: Staging)

| Tag | Direction | Type | Description |
|---|---|---|---|
| Demand | Input | BOOL | Cooling is needed, so a unit should run |
| Alm1, Alm2, Alm3 | Input | BOOL | Each unit's StartFailAlm |
| RotateNow | Input | BOOL | Rising edge steps the lead to the next healthy unit |
| RotateTime | Input | TIME | Timed rotation interval (T#0s disables) |
| Req1, Req2, Req3 | Output | BOOL | Start request to each unit |
| Stop1, Stop2, Stop3 | Output | BOOL | Stop command to each unit (inverse of ReqN) |
| LeadUnit | Output | INT | Current lead unit (0 = none available) |
| AllFaulted | Output | BOOL | Every unit is alarmed |
| Lead | Internal | INT | Current lead selection |
| Preferred | Internal | INT | Unit where the lead search starts |
| Alm | Internal | ARRAY[1..3] OF BOOL | Alarm inputs as an array for the search loop |
| i, idx | Internal | INT | Loop counter and wrapped unit index |
| rtRotate | Internal | R_TRIG | Rising-edge detector for RotateNow |
| tRotate | Internal | TON | Timed rotation interval |

## PLC_PRG top-level signals and wiring

| Tag | Type | Description |
|---|---|---|
| Demand | BOOL | Manual demand switch feeding Staging |
| RotateNow | BOOL | Manual rotate trigger |
| RotateTime | TIME | Rotation interval, set online |
| Pump1, Pump2, Pump3 | FB_Equipment | Equipment instances |
| Staging | FB_Staging | Staging instance |

| Connection | Signal |
|---|---|
| Staging.AlmN | PumpN.StartFailAlm |
| PumpN.StartReq | Staging.ReqN |
| PumpN.StopCmd | Staging.StopN |
| PumpN.RunFB, PumpN.ResetCmd | Set by hand in simulation |

## Original single-pump logic (still in PLC_PRG)

Kept as the baseline that FB_Equipment was tested against.

| Tag | Direction | Type | Description |
|---|---|---|---|
| StartPB | Input | BOOL | Start button |
| STOPPB | Input | BOOL | Stop button (normally closed logic) |
| PumpFB | Input | BOOL | Pump run feedback |
| ResetPB | Input | BOOL | Alarm reset |
| PumpRun | Output | BOOL | Pump run command |
| FailToStart | Alarm | BOOL | Latched fail-to-start alarm |
| tFail | Internal | TON | 5 s feedback timeout |

## FB_RoomModel (instance: ROOM)

| Tag | Direction | Type | Description |
|---|---|---|---|
| ITLoad_kW | Input | REAL | Heat load from the IT equipment |
| CoolingSpeed | Input | REAL | Controller output, 0 to 100% |
| RunCmd1, RunCmd2, RunCmd3 | Input | BOOL | Run commands from the units |
| Fail1, Fail2, Fail3 | Input | BOOL | Fault injection: unit never confirms running |
| Hold | Input | BOOL | Freezes the room while TRUE |
| RoomTemp | Output | REAL | Room temperature, °C (starts at 24.0) |
| Cooling_kW | Output | REAL | Total cooling delivered |
| RunFB1, RunFB2, RunFB3 | Output | BOOL | Simulated run feedback |

Constants: unit capacity 50 kW, thermal mass 300 kJ/°C, scan time 0.02 s,
TimeScale 5.0, floor 18 °C.

## Temperature control (PID_FIXCYCLE, instance: Pid)

| Pin | Value |
|---|---|
| ACTUAL | SetPoint (24.0), swapped for cooling action |
| SET_POINT | ROOM.RoomTemp |
| KP, TN, TV | 40.0, 60.0, 0.0 |
| Y_MIN, Y_MAX | 0.0, 100.0 |
| Y_OFFSET, Y_MANUAL | 0.0, 0.0 |
| CYCLE | 0.02 |
| Y | CoolSpeed |

## Additional PLC_PRG signals

| Tag | Type | Description |
|---|---|---|
| RunTest | BOOL | Starts a test: releases the room and requests cooling |
| Demand | BOOL (default TRUE) | Cooling enabled, ANDed with RunTest |
| ITLoad | REAL (default 30.0) | IT load in kW |
| SetPoint | REAL (24.0) | Temperature setpoint |
| CoolSpeed | REAL | Cooling speed from the PID |
| Temp | REAL | Copy of the room temperature for tracing |
| PidManual, PidReset | BOOL | PID manual mode and reset |
| FailToStart | Alarm | BOOL | Latched fail-to-start alarm |
| tFail | Internal | TON | 5 s feedback timeout |

## FB_TempAlarm (instance: TempAlm)

| Tag | Direction | Type | Description |
|---|---|---|---|
| Temp | Input | REAL | Room temperature (ROOM.RoomTemp) |
| WarnLimit | Input | REAL | Warning limit, default 25.5 °C |
| HighLimit | Input | REAL | High limit, default 27.0 °C |
| Delay | Input | TIME | Time above a limit before the alarm sets, default 3 s |
| ResetCmd | Input | BOOL | Clears both latched alarms |
| WarnAlm | Output | BOOL | Latched warning |
| HighAlm | Output | BOOL | Latched high alarm |
| tWarn, tHigh | Internal | TON | Delay timers |

PLC_PRG additions: AlarmReset (BOOL, manual reset), WarnAlmOut (BOOL).
