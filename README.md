# Critical Facility Controls

Simulated data center cooling and power controls, written in IEC 61131-3
ladder logic and structured text with CODESYS 3.5 SP22.

## Status
In progress. Complete: a reusable equipment block (FB_Equipment) with a
latched fail-to-start alarm, and lead/lag staging (FB_Staging) across three
units with automatic handover, a stop path, and lead rotation, tested in
simulation. Next: a room-temperature plant model with PID control.

## What's built
- **FB_Equipment**: start/stop latch with stop and fault interlocks,
  5 s run-feedback timeout, latched fail-to-start alarm with reset, and
  a trip that removes the run command
- **Three independent instances**, verified so that a fault on one unit
  does not affect the others
- **FB_Staging**: picks the lead unit, hands over to the next healthy
  unit when the lead alarms, stops units that are not requested, and
  reports when all units are faulted
- **Lead rotation**: manual and timed, skipping alarmed units

![Pump start/stop ladder logic](docs/pump-ladder.png)

## Known limitations
- Changeover is instantaneous (no start-then-stop handover)
- One unit runs at a time
- Staging reacts to start-failure alarms only
- Feedback and demand are set by hand in simulation

## Planned
- Room-temperature plant model and PID control
- HMI and fault injection, then power transfer sequencing
- Plant model in Python, linked over Modbus TCP

## Documentation
- [I/O list](docs/io-list.md)
- [FB_Equipment interface](docs/fb-equipment.md)
- [Sequence of operations](docs/sequence-of-operations.md)
- [Test log](docs/test-log.md)

## Tools
CODESYS 3.5 SP22, IEC 61131-3 (ladder logic, structured text)
