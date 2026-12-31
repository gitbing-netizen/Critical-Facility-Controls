# Critical Facility Controls

Simulated data center cooling controls, written in IEC 61131-3 ladder logic
and structured text with CODESYS 3.5 SP22. A simulated room, three cooling
units, lead/lag staging, and a PI temperature loop, all tested in simulation.

## Status
In progress. Complete: reusable equipment block with latched fail-to-start
alarm, lead/lag staging with handover, stop path and rotation, a room
thermal model, and a tuned PI temperature loop, with startup, load-step and
equipment-failure tests recorded. Next: a high-temperature alarm.

## Key results
Tuned loop (KP 40, TN 60), simulated at TimeScale 5:

- **Startup:** peak about 25.3 °C, no undershoot, settles at 60% fan speed
  for a 30 kW load
- **Load step, 30 to 40 kW:** peak about 0.46 °C above setpoint, speed
  settles at 80%, recovers in about 2 minutes
- **Lead unit failure:** the standby takes over, with a peak of about
  27.5 °C and recovery in about 4 minutes. The rise is set by about 7 s
  of dead time (5 s failure timeout plus 2 s feedback delay), not by the
  tuning
- With the lead unit failing, both alarms set and latched, and cleared on reset

![Startup, load step](docs/tuning-load-step.png)
![Lead unit failure and standby takeover](docs/tuning-fault.png)

## What's built
- **FB_Equipment**: start/stop latch with stop and fault interlocks, 5 s
  run-feedback timeout, latched alarm with reset, and a trip that removes
  the run command. Also catches a unit that loses feedback while running
- **Three independent instances**, verified so that a fault on one unit
  does not affect the others
- **FB_Staging**: picks the lead unit, hands over to the next healthy unit
  when the lead alarms, stops units that are not requested, reports when
  all units are faulted, and rotates the lead manually or on a timer
- **FB_RoomModel**: room heat balance, with cooling provided only by units
  that report running, a simulated feedback delay, and fault injection
- **PI temperature control** using PID_FIXCYCLE, output limited to 0 to 100%
- Two-level latched high-temperature alarm (25.5 and 27.0 °C, 3 s delay)

![Equipment block ladder logic](docs/pump-ladder.png)

## Known limitations
- Simulation only. Feedback comes from the room model, and demand and
  faults are written by hand
- Results depend on TimeScale. The equipment timers run in real time, so
  the failure rise at TimeScale 1 would be about a fifth as large
- One unit runs at a time, with no second-stage start for high demand
- Rotation changeover is instantaneous
- The room has no heat loss to its surroundings and no sensor noise
- The effect of Y_OFFSET has not been tested
- The high alarm is marginal at TimeScale 5, because the room is over its limit for only a few seconds

## Planned
- Second-stage start when the PID saturates (the N in N+1)
- Plant model in Python, linked over Modbus TCP
- HMI and fault-injection controls
- Power transfer sequencing

## Documentation
- [I/O list](docs/io-list.md)
- [FB_Equipment interface](docs/fb-equipment.md)
- [Sequence of operations](docs/sequence-of-operations.md)
- [Test log](docs/test-log.md)
- [Tuning log](docs/tuning-log.md)

## Tools
CODESYS 3.5 SP22 (soft PLC, simulation mode), IEC 61131-3 (ladder logic,
structured text), Util library PID_FIXCYCLE
