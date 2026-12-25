# Test Log: Pump Start/Stop with Fail-to-Start Alarm

Tested in CODESYS 3.5 SP22 simulation mode. Inputs were set by hand
in online mode, so the tester acts as the operator and the pump feedback.

| # | Scenario | Inputs | Expected | Actual | Evidence |
|---|---|---|---|---|---|
| 1 | Fail-to-start timing | PumpFB FALSE, pulse StartPB | PumpRun latches, timer counts toward 5 s | Matches | ![timing](pump-timing.png) |
| 2 | Trip, alarm latch, lockout | Timer completes, StartPB held | FailToStart sets and holds, PumpRun drops, timer resets, start blocked | Matches | ![tripped](pump-tripped.png) |
| 3 | Reset | StartPB held, ResetPB TRUE | FailToStart clears | Matches. With StartPB still held, the pump restarted immediately | ![reset](pump-reset.png) |
| 4 | Latch | Release StartPB with pump running | PumpRun stays on | Matches | Observed, no screenshot |
| 5 | Healthy start | PumpFB TRUE, pulse StartPB | PumpRun on, no alarm | Matches | ![Start](pump-start.png) |
| 6 | Stop | STOPPB TRUE while running | PumpRun drops and stays off | Matches | Observed, no screenshot |

## Observations
- Resetting with StartPB held restarts the pump at once. Real equipment
  usually needs a fresh start command after a reset. Possible future change.

## FB_Equipment (reusable block), instance Pump1

The same scenarios as the single-pump tests, re-run on the function block
to confirm it behaves identically. Inputs were set by hand on the instance
pins in CODESYS simulation mode. The test started with an alarm left
latched from earlier experiments, which the first reset cleared.

| # | Scenario | Set | Expected | Actual | Evidence |
|---|---|---|---|---|---|
| 1 | Healthy start and latch | RunFB TRUE, pulse StartReq | RunCmd on and held, no alarm | Matches. RunCmd stayed on after StartReq was released | ![](pump1-healthy-start.png) |
| 2 | Stop | StopCmd TRUE, then FALSE | RunCmd drops, stays off | Matches | ![](pump1-stop.png) |
| 3 | Fail to start | RunFB FALSE, pulse StartReq | RunCmd latches, after 5 s alarm sets and RunCmd drops | Matches. RunCmd dropped at the moment the alarm set | Observed, no screenshot |
| 4 | Alarm holds, lockout | RunFB TRUE, StartReq TRUE | Alarm stays on, RunCmd stays off | Matches | ![](pump1-lockout.png) |
| 5 | Reset | StartReq FALSE, ResetCmd TRUE, then FALSE | Alarm clears and stays cleared, pump does not restart | Matches | ![](pump1-reset.png) |
| 6 | Start after reset | Pulse StartReq, RunFB TRUE | RunCmd on, no alarm | Matches | Observed, no screenshot |
| 7 | Stop wins | StopCmd TRUE and StartReq TRUE | RunCmd stays FALSE | Matches | ![](pump1-stop-wins.png) |

Result: FB_Equipment matched the original single-pump behavior in every
scenario run.

## Three instances (Pump1, Pump2, Pump3)

| Scenario | Set | Expected | Actual | Evidence |
|---|---|---|---|---|
| Fault isolation | Pump1 and Pump3 running with RunFB TRUE. Pump2 with RunFB FALSE and alarm latched | Pump2 alarm and lockout do not affect Pump1 or Pump3 | Matches. Pump1 and Pump3 kept RunCmd TRUE with no alarm | ![](three-pumps-isolation.png) |

Result: each instance keeps its own timer and alarm state.

## Lead/lag staging (FB_Staging)

FB_Staging reads each pump's StartFailAlm and drives each pump's StartReq.
Unit 1 is preferred. If the lead alarms, the next healthy unit becomes lead.
Pump inputs (RunFB, ResetCmd) and Demand were set by hand in simulation.
StartReq on each pump comes from staging.

| # | Scenario | Set | Expected | Actual | Evidence |
|---|---|---|---|---|---|
| 1 | Takeover | Demand TRUE, Pump1 RunFB FALSE until it trips | Pump1 alarms, LeadUnit moves to 2, Pump2 starts | Matches | ![](staging-takeover.png) |
| 2 | Second handover | Pump2 RunFB FALSE until it trips | LeadUnit moves to 3, Pump3 starts | Matches | ![](staging-second-handover.png) |
| 3 | All faulted | Pump3 RunFB FALSE until it trips | LeadUnit 0, all requests FALSE, AllFaulted TRUE | Matches | ![](staging-all-faulted.png) |
| 4 | Recovery | Pump1 RunFB TRUE, pulse ResetCmd | Alarm clears, AllFaulted FALSE, LeadUnit 1, Pump1 starts | Matches | ![](staging-recovery.png) |
| 5 | Lead returns while another unit still runs | Pump1 tripped, Pump2 took over, then Pump1 reset with RunFB TRUE | Only the requested unit (Pump1) runs | **Does not match.** LeadUnit returned to 1 and Pump1 started, but Pump2 stayed latched on, so two units ran | ![](two-pumps-on.png) |
| 6 | Same as 5, with stop path | Pump1 tripped, Pump2 took over, then Pump1 reset with RunFB TRUE | Only Pump1 runs | Matches. Lead returned to Pump1 and Pump2 was stopped, so only one unit ran | ![](staging-handover-stop-path.png) | 
| 7 | Demand removed | Demand FALSE with Pump1 running | All requests FALSE, all stops TRUE, every unit stops | Matches after fix (see Finding) | ![](staging-demand-off.png) |

### Finding
Demand-off test showed the lead unit still running with Stop1 FALSE.
Cause: the stop assignments were inside the IF Demand block, so they did
not run when demand was removed. Fix: moved them outside the block.
Retest: all units stopped.

### Notes
- The block's output pins showed no value at first. After updating the
  box for the renamed output (PumpCmd to RunCmd), the values displayed.
- RunFB was set by hand, so it stayed TRUE after the pump stopped. Real
  feedback would drop.
- The timer is internal to the block, so its elapsed time isn't visible
  from PLC_PRG. The 5 s trip was confirmed by observing when the alarm set.
- PLC_PRG still contains the original single-pump logic. Pump1 was tested
  through its own pins, separate from it.
