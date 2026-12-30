# Tuning Log: Room Temperature PI Loop

PI control of a simulated room using PID_FIXCYCLE (Util library), with
TV = 0 (no derivative). Values below are read off trace gridlines, so they
are approximate.

## Setup

| Item | Value |
|---|---|
| Setpoint | 24.0 °C |
| IT load | 30 kW (40 kW in the step tests) |
| Cooling per unit | 50 kW at 100% speed |
| Thermal mass | 300 kJ/°C |
| Feedback delay | 2 s after the run command |
| Output limits | 0 to 100% |
| Scan time | 20 ms |

Balance points for one unit: 30 kW needs about 60% speed, 40 kW needs 80%.

The PID's ACTUAL and SET_POINT pins are swapped so the controller is
cooling-acting (output rises when the room is too warm).

**TimeScale** multiplies how fast the room heats and cools. It does not
change the PID or the equipment timers, so results at different TimeScale
values are not comparable. Every row states its value.

## Method
A trace records Temp, SetPoint, and CoolSpeed. The room is held at 24.0
until RunTest goes TRUE, so each run starts from the same condition, and
the trace triggers on that edge. A gain change takes effect when the PID
is reset.

## Startup runs

| Run | KP | TN (s) | Y_OFFSET | TimeScale | Temp peak (°C) | Time to peak | Undershoot | Settling | Notes |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 10 | 60 | 0 | 1.0 | 27.3 | about 1m50s | about 23.4 at 5m30s | within 0.2 °C at about 7 min | CoolSpeed peaked at about 78%. Lightly damped. An earlier attempt started at 24.6 and was discarded |
| 2 | 10 | 60 | 0 | 5.0 | 28.6 | about 26 s | none | still 0.85 above at the 2 min end of the recording | CoolSpeed peaked at 67% |
| 3 | 40 | 60 | 0 | 5.0 | about 25.3 | about 10 s | none | within about 0.1 °C by 5 min | CoolSpeed peaked at about 62%, settled at 60% |
| 4 | 40 | 60 | 0 | 5.0 | about 25.3 | about 10 s | none | within about 0.1 °C by 3.5 min | Startup portion of the load-step run, repeats run 3 |

![Run 1, TimeScale 1.0](tuning-run1.png)

## Load step

| Run | KP | TN (s) | Y_OFFSET | TimeScale | Step | Peak above 24 | Time to peak | Settled CoolSpeed | Within 0.1 °C |
|---|---|---|---|---|---|---|---|---|---|
| L1 | 40 | 60 | 0 | 5.0 | 30 to 40 kW on a settled loop | about 0.46 °C | about 10 s | 80% | about 2 min |
| L2 | 40 | 20 | 60 | 5.0 | 40 kW (start condition not recorded) | about 0.4 °C | about 7 to 10 s | 80% | about 35 to 40 s |

L2 changed TN and Y_OFFSET together, so it does not isolate either one.

![Startup and load step, KP 40 TN 60](tuning-load-step.png)

## Equipment failure

| Run | Event | Settings | Peak | Recovery | Notes |
|---|---|---|---|---|---|
| F1 | Fail1 written at about 5 min on a settled loop at 30 kW | KP 40, TN 60, Y_OFFSET 0, TimeScale 5.0 | about 27.5 °C | within about 0.1 °C about 4 min after the fault | Pump1 tripped after 5 s, Pump2 took over, cooling restored after about 7 s. CoolSpeed saturated at 100% briefly, then settled at 60%, with no windup or undershoot |

![Lead unit failure](tuning-fault.png)

## Observations
- Raising KP from 10 to 40 cut the startup peak from 28.6 to about 25.3 °C
  at the same TN and TimeScale. The proportional term acts at once, so
  less heat builds up before the integral catches up.
- The startup overshoot exists because the integral starts at zero while
  the output needs to reach about 60%.
- At the same gains (KP 10, TN 60), TimeScale 5 gave a higher peak (28.6 vs
  27.3) than TimeScale 1, because the room outruns the integral. The
  response went from ringing (undershoot to 23.4) to no undershoot.
- With KP 40, the loop found the new balance point (80%) for a 40 kW load
  without help.
- The failure peak is set by the dead time, about 7 s of no cooling at
  30 kW against the room's thermal mass. Tuning cannot reduce it. The
  controller's job is the recovery, and it recovered cleanly.

## Open questions
- Whether Y_OFFSET acts continuously or only when the PID is reset
  (the Util documentation does not say). Not yet tested.

## Chosen settings
KP 40, TN 60, TV 0, Y_OFFSET 0, output 0 to 100%. All results above for
these settings are at TimeScale 5.0.
