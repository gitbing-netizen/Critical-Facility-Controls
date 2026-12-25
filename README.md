# Critical Facility Controls

Simulated data center cooling and power controls, written in IEC 61131-3
ladder logic with CODESYS 3.5 SP22.

## Status
Complete: single-pump block and reusable FB_Equipment, tested in simulation. Next: multiple instances, then lead/lag staging.

## What's built
- Start/stop latch with stop and fault interlocks
- Run-feedback timeout (5 s) with a latched fail-to-start alarm
- Alarm reset, and a trip that removes the run command
![Pump ladder logic](docs/pump-ladder.png)
- Reusable equipment function block (FB_Equipment), tested on instance Pump1
- FB_Equipment tested on three independent instances
## Planned

- Lead/lag staging with standby takeover
- PID temperature control against a plant model
- HMI and fault injection, then power transfer sequencing

## Documentation
- [I/O list](docs/io-list.md)
- [Sequence of operations](docs/sequence-of-operations.md)
- [FB Equimpent](docs/fb-equipment.md)  
- [Test log](docs/test-log.md)
  
## Tools
CODESYS 3.5 SP22, IEC 61131-3 ladder logic
