# Critical Facility Controls

Simulated data center cooling and power controls, written in IEC 61131-3
ladder logic with CODESYS 3.5 SP22.

## Status
In progress. Complete: pump start/stop block with latched fail-to-start
alarm, tested in simulation.
Next: reusable function block, then lead/lag staging.

## What's built
- Start/stop latch with stop and fault interlocks
- Run-feedback timeout (5 s) with a latched fail-to-start alarm
- Alarm reset, and a trip that removes the run command
![Pump ladder logic](docs/pump-ladder.png)

## Planned
- Reusable equipment function block (N units)
- Lead/lag staging with standby takeover
- PID temperature control against a plant model
- HMI and fault injection, then power transfer sequencing

## Documentation
- [I/O list](docs/io-list.md)
- [Sequence of operations](docs/sequence-of-operations.md)
- [Test log](docs/test-log.md)
- 
## Tools
CODESYS 3.5 SP22, IEC 61131-3 ladder logic
