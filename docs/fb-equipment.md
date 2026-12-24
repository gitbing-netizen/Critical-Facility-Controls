# FB_Equipment: Interface

Reusable start/stop block with run-feedback monitoring and a latched
fail-to-start alarm. One instance per piece of equipment.

| Name | Direction | Type | Description |
|---|---|---|---|
| StartReq | Input | BOOL | Request to start |
| StopCmd | Input | BOOL | Stop (overrides start) |
| RunFB | Input | BOOL | Run feedback from the equipment |
| ResetCmd | Input | BOOL | Clears the latched alarm |
| RunCmd | Output | BOOL | Run command (latched) |
| StartFailAlm | Output | BOOL | Latched fail-to-start alarm |
| tStartFail | Internal | TON | 5 s run-feedback timeout |

## Behavior
- RunCmd latches on StartReq and drops on StopCmd or StartFailAlm.
- If RunCmd is on and RunFB is not true for 5 s, StartFailAlm sets.
- StartFailAlm holds until ResetCmd, and blocks restarts while active.
