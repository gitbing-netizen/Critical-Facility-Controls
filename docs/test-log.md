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
