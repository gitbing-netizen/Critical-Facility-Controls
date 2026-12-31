# Test Log

All tests were run in CODESYS 3.5 SP22 simulation mode. Inputs were set
by hand in online mode, so the tester acts as the operator and as the
equipment feedback.

## Original single-pump logic (baseline)

| # | Scenario | Inputs | Expected | Actual | Evidence |
|---|---|---|---|---|---|
| 1 | Fail-to-start timing | PumpFB FALSE, pulse StartPB | PumpRun latches, timer counts toward 5 s | Matches | ![](pump-timing.png) |
| 2 | Trip, alarm latch, lockout | Timer completes, StartPB held | FailToStart sets and holds, PumpRun drops, timer resets, start blocked | Matches | ![](pump-tripped.png) |
| 3 | Reset | StartPB held, ResetPB TRUE | FailToStart clears | Matches. With StartPB held, the pump restarted immediately | ![](pump-reset.png) |
| 4 | Latch | Release StartPB with pump running | PumpRun stays on | Matches | Observed, no screenshot |

## FB_Equipment (reusable block), instance Pump1

The same scenarios re-run on the function block to confirm it behaves
identically to the original logic.

| # | Scenario | Set | Expected | Actual | Evidence |
|---|---|---|---|---|---|
| 1 | Healthy start and latch | RunFB TRUE, pulse StartReq | RunCmd on and held, no alarm | Matches. RunCmd stayed on after StartReq was released | ![](pump1-healthy-start.png) |
| 2 | Stop | StopCmd TRUE, then FALSE | RunCmd drops, stays off | Matches | ![](pump1-stop.png) |
| 3 | Fail to start | RunFB FALSE, pulse StartReq | RunCmd latches, after 5 s alarm sets and RunCmd drops | Matches. RunCmd dropped when the alarm set | Observed, no screenshot |
| 4 | Alarm holds, lockout | RunFB TRUE, StartReq TRUE | Alarm stays on, RunCmd stays off | Matches | ![](pump1-lockout.png) |
| 5 | Reset | StartReq FALSE, ResetCmd TRUE, then FALSE | Alarm clears and stays cleared, pump does not restart | Matches | ![](pump1-reset.png) |
| 6 | Start after reset | Pulse StartReq, RunFB TRUE | RunCmd on, no alarm | Matches | Same state as test 1 |
| 7 | Stop wins | StopCmd TRUE and StartReq TRUE | RunCmd stays FALSE | Matches | ![](pump1-stop-wins.png) |

Result: FB_Equipment matched the original single-pump behavior in every
scenario run.

## Three instances (Pump1, Pump2, Pump3)

| Scenario | Set | Expected | Actual | Evidence |
|---|---|---|---|---|
| Fault isolation | Pump1 and Pump3 running with RunFB TRUE. Pump2 with RunFB FALSE and alarm latched | Pump2's alarm and lockout do not affect Pump1 or Pump3 | Matches. Pump1 and Pump3 kept RunCmd TRUE with no alarm | ![](three-pumps-isolation.png) |

Result: each instance has independent state.

## Lead/lag staging (FB_Staging)

FB_Staging reads each pump's StartFailAlm and drives each pump's
StartReq and StopCmd. Demand was a manual switch, and RunFB and ResetCmd
were set by hand.

| # | Scenario | Set | Expected | Actual | Evidence |
|---|---|---|---|---|---|
| 1 | Takeover | Demand TRUE, Pump1 RunFB FALSE until it trips | Pump1 alarms, LeadUnit moves to 2, Pump2 starts | Matches | ![](staging-takeover.png) |
| 2 | Second handover | Pump2 RunFB FALSE until it trips | LeadUnit moves to 3, Pump3 starts | Matches | ![](staging-second-handover.png) |
| 3 | All faulted | Pump3 RunFB FALSE until it trips | LeadUnit 0, all requests FALSE, AllFaulted TRUE | Matches | ![](staging-all-faulted.png) |
| 4 | Recovery | Pump1 RunFB TRUE, pulse ResetCmd | Alarm clears, AllFaulted FALSE, LeadUnit 1, Pump1 starts | Matches | ![](staging-recovery.png) |
| 5 | Lead returns while another unit runs (before stop path) | Reset Pump1 while Pump2 is latched on | Only the requested unit runs | Did not match. Pump1 started and Pump2 stayed on, so two units ran | ![](staging-two-running.png) |
| 6 | Same case with stop path | Same sequence | Only Pump1 runs | Matches. Pump2 was stopped when the lead returned to Pump1 | ![](staging-stop-path.png) |
| 7 | Demand removed | Demand FALSE with a unit running | All requests FALSE, all stops TRUE, every unit stops | Matches | ![](staging-demand-off.png) |

Test 5 shows the missing stop path that test 6 confirms was added.

## Lead rotation

| # | Scenario | Set | Expected | Actual | Evidence |
|---|---|---|---|---|---|
| 1 | Manual rotate, 1 to 2 | Pulse RotateNow | LeadUnit 2, Pump2 runs, Pump1 stops | Matches | ![](staging-rotation.png) |
| 2 | Manual rotate, 2 to 3 | Pulse RotateNow | LeadUnit 3, Pump3 runs, Pump2 stops | Matches | Observed, no screenshot |
| 3 | Wrap-around | Pulse RotateNow | LeadUnit 1, Pump1 runs, others stopped | Matches | ![](staging-rotation-wrap.png) |
| 4 | One pulse, one step | Hold RotateNow TRUE for several seconds | Lead advances once, then holds | Matches. The lead stepped once and stayed while the input was held | Observed, no screenshot |
| 5 | Skip a faulted unit | Pump1 tripped, pulse RotateNow | Lead alternates between 2 and 3, skipping Pump1 | Matches | ![](staging-rotation-skip.png) |
| 6 | Timed rotation | RotateTime T#30s, Demand TRUE, Pump1 alarmed | Lead alternates between 2 and 3 about every 30 s with no pulses | Matches | ![](staging-timed-rotation-1.png) ![](staging-timed-rotation-2.png) |
| 7 | Demand drop restarts interval | Drop Demand, restore it | Interval restarts from zero | Matches. The lead did not step until a full 30 s of run time had passed | Observed, no screenshot |
| 8 | Regression with rotation off | RotateTime T#0s, rerun takeover, handover, all faulted, recovery, stop path, demand off | Earlier staging results unchanged | Matches | ![](staging-regression-handover.png) |

## Room model validation (open loop)

ITLoad 30 kW, one unit running, set speed by hand.

| Cooling speed | Cooling | Expected | Observed |
|---|---|---|---|
| 0% | 0 kW | Rises about 0.1 °C/s | Matches |
| 60% | 30 kW | Holds | Matches. Held at 24.2 (0.2 °C gained during the 2 s feedback delay) |
| 100% | 50 kW | Falls about 0.067 °C/s | Matches |
| Demand FALSE | 0 kW | Rises, as no unit runs | Matches |

## Notes
- The unconnected output pins on a block show no value in online view,
  so outputs were read through connected variables or the variable table.
- RunFB was set by hand, so it stayed TRUE after a pump stopped. Real
  feedback would drop.
- Rotation changeover is instantaneous in simulation.
- PLC_PRG still contains the original single-pump logic. Pump1 was tested
  through its own pins, separate from it.
## Room model validation (open loop)

IT load 30 kW, one unit running, speed set by hand.

| Cooling speed | Cooling | Expected | Observed |
|---|---|---|---|
| 0% | 0 kW | Rises about 0.1 °C/s at TimeScale 1 | Matches |
| 60% | 30 kW | Holds | Matches. Held at 24.2, which is 0.2 °C gained during the 2 s feedback delay at startup |
| 100% | 50 kW | Falls about 0.067 °C/s | Matches |
| Demand FALSE | 0 kW | Rises, since no unit runs | Matches |
| Floor | n/a | Does not fall below 18 °C | Matches, minimum seen was 18 |

## Temperature control tests
Startup, load-step, and equipment-failure runs, with settings and
readings, are in the [tuning log](tuning-log.md).

## High-temperature alarm

Equipment failure run (Fail1 written on a settled loop at 30 kW, KP 40,
TN 60, TimeScale 5.0). Limits 25.5 and 27.0 °C, delay 3 s.

| # | Scenario | Expected | Actual | Evidence |
|---|---|---|---|---|
| 1 | Warning | Sets after the room is above 25.5 for 3 s | Set about 6 s after the fault, about 3 s after the crossing | ![](tuning-fault-alarms.png) |
| 2 | High alarm | Sets if the room stays above 27.0 for 3 s | Set about 8 s after the fault. The peak was about 27.4 °C, so this is marginal | same |
| 3 | Latching | Both stay on after the temperature falls | Matches | same |
| 4 | Reset | Both clear on AlarmReset with the room below 25.5 | Matches (reset at about 25 °C) | same |
| 5 | Reset above a limit | Alarm clears while reset is held, and sets again on release while the condition persists | Matches. Cleared with reset TRUE, returned immediately when reset went FALSE | observed, no screenshot |
| 6 | No false alarm on load step | 30 to 40 kW step on a settled loop trips neither alarm | Matches. Neither WarnAlm nor HighAlm set | observed, no screenshot |
