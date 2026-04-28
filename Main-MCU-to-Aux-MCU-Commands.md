## [](#header-2) Main MCU to Aux MCU Commands    
All these commands get answers // PAGE TO BE UPDATED (PARTIALLY UPDATED) // 

Note: byte position is relative to payload.

| Byte 0-1 | Byte 2-551 | Description |  
|:---------|:-----------|:------------|
| 0x0001   | DNC        | Aux MCU Sleep |
| 0x0002   | DNC        | USB Attach |
| 0x0003   | DNC        | NiMH slow charge Start |
| 0x0004   | ???        | NiMH Recovery charge |
| 0x0005   | DNC        | NiMH Charge Start |   
| 0x0006   | DNC        | No Comms Unavailable |   
| 0x0007   | ???        | Type Shortcut |   
| 0x0008   | DNC        | USB Detach |   
| 0x0009   | DNC        | Functional Test Start |   
| 0x000A   | 2B status  | Main Status Cache Update |   
| 0x000B   | DNC        | NiMH Charge Stop |   
| 0x000C   | 1B bat pct | Set Battery Level |
| 0x000D   | ???        | Get Status |
| 0x000E   | ???        | NiMH Danger Charge |
| 0x000F   | ???        | Disable BLE |
| 0x0010   | ???        | NiMH Trickle |
| **Debug Command** | 
| 0x1000   | ??? | DTM Rx Start |
| 0x1001   | ??? | Tx Tone Cont |
| 0x1002   | ??? | DTM Stop |
| 0x1003   | ??? | Force Charge Voltage |
| 0x1004   | ??? | Stop Forced Charge |
