# Critical Facility Controls

Simulated data center cooling and power controls, written in IEC 61131-3
ladder logic and structured text with CODESYS 3.5 SP22.

## Status
In progress. Complete: a reusable equipment block (FB_Equipment) with a
latched fail-to-start alarm, and lead/lag staging (FB_Staging) across three
units, tested in simulation. Next: a stop path in staging, then lead
rotation and a plant model with PID control.

## What's built
- **FB_Equipment**: start/stop latch with stop and fault interlocks,
  5 s run-feedback timeout, latched fail-to-start alarm with reset, and
  a trip that removes the run command
- **Three independent instances**, verified so that a fault on one unit
  does not affect the others
- **FB_Staging**: picks the lead unit, hands over to the next healthy
  unit when the lead alarms, and reports when all units are faulted

![Pump start/stop ladder logic](docs/pump-ladder.png)

## Known limitations
- Staging does not yet stop units that are no longer requested, so two
  units can run after a lead change
- Fixed unit priority (no lead rotation)
- Feedback and demand are set by hand in simulation

## Planned
- Stop path from staging to each unit
- Lead rotation to share runtime
- Room-temperature plant model and PID control
- HMI and fault injection, then power transfer sequencing

## Documentation
- [I/O list](docs/io-list.md)
- [FB_Equipment interface](docs/fb-equipment.md)
- [Sequence of operations](docs/sequence-of-operations.md)
- [Test log](docs/test-log.md)

## Tools
CODESYS 3.5 SP22, IEC 61131-3 (ladder logic, structured text)
