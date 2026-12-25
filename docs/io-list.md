# I/O List

All signals are simulated. Inputs are set by hand in CODESYS simulation
mode. In a real installation, the source column shows where each signal
would come from.

## FB_Equipment (one instance per unit: Pump1, Pump2, Pump3)

| Tag | Direction | Type | Description | Real-world source or destination |
|---|---|---|---|---|
| StartReq | Input | BOOL | Request to start | Driven by FB_Staging (ReqN) |
| StopCmd | Input | BOOL | Stop, overrides start | Operator stop, interlocks |
| RunFB | Input | BOOL | Run feedback | Starter auxiliary contact, flow switch, or VFD status |
| ResetCmd | Input | BOOL | Clears the latched alarm | Operator reset |
| RunCmd | Output | BOOL | Run command (latched) | Motor starter or VFD run command |
| StartFailAlm | Output | BOOL | Latched fail-to-start alarm | BMS/SCADA alarm list |
| tStartFail | Internal | TON | 5 s run-feedback timeout | n/a |

## FB_Staging (instance: Staging)

| Tag | Direction | Type | Description |
|---|---|---|---|
| Demand | Input | BOOL | Cooling is needed, so a unit should run |
| Alm1, Alm2, Alm3 | Input | BOOL | Each unit's StartFailAlm |
| Req1, Req2, Req3 | Output | BOOL | Start request to each unit |
| LeadUnit | Output | INT | Current lead unit (0 = none available) |
| AllFaulted | Output | BOOL | Every unit is alarmed |
| Lead | Internal | INT | Working copy of the lead selection |

## PLC_PRG top-level signals

| Tag | Type | Description |
|---|---|---|
| Demand | BOOL | Manual demand switch feeding Staging |
| Pump1, Pump2, Pump3 | FB_Equipment | Equipment instances |
| Staging | FB_Staging | Staging instance |

## Original single-pump logic (still in PLC_PRG)

Kept as the baseline that FB_Equipment was tested against.

| Tag | Direction | Type | Description |
|---|---|---|---|
| StartPB | Input | BOOL | Start button |
| STOPPB | Input | BOOL | Stop button (normally closed logic) |
| PumpFB | Input | BOOL | Pump run feedback |
| ResetPB | Input | BOOL | Alarm reset |
| PumpRun | Output | BOOL | Pump run command |
| FailToStart | Alarm | BOOL | Latched fail-to-start alarm |
| tFail | Internal | TON | 5 s feedback timeout |
