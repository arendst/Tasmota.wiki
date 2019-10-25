TuyaMCU module is used with Tuya devices (dimmers, curtain motors, humidifiers, etc) employing a secondary MCU to facilitate communication between Tasmota and that MCU. 

In those devices the Wi-Fi module takes care of Wi-Fi and software features while the MCU controls the hardware based on commands from the module or built-in controls (buttons, switches, remotes and similar) and reports its status back to the Wi-Fi module. TuyaMCU maps all the different functions to Tasmota components and issues serial commands to the MCU and interprets status messages sent over serial from the MCU.

# TuyaMCU command
The TuyaMCU module introduces a new command [`TuyaMCU`](commands#tuyamcu) which maps the FunctionIDs to DpIds. 
> Used only if your device is defined as module `TuyaMCU (54)` (formerly: `Tuya Dimmer (54)`) .

## DpId
All the components (relays, dimmers, switches, lights, sensors, etc) controlled by the MCU are identified by a DpId.    
Whenever a command is sent to the MCU, this DpId dictates which component needs to be changed and same is used when the status is received from MCU.    

There is no way the Wi-Fi module firmware knows the function of each DpId, so, just like [configuring GPIOs](Configuration-Procedure-for-New-Devices) for your device, you need to map DpId's with their functions.

## FunctionID
FunctionID defines which type of [component](components) is located at which DpId. 

TuyaMCU module supports the following:  

Component| FunctionId
-|-
Switch1 to Switch4 | 1 to 4
Relay1 to Relay8 | 11 to 18
Dimmer | 21
Power (in deci Watt) | 31
Current (in milli Amps) | 32
Voltage (in deci Volt) | 33
Relay Inverted1 to Relay Inverted8 | 41 to 48

> Array of various Tuya devices is vast and this component is under active development which means the function list may expand in the future. Currently it might not be possible to implement all functions of your device (for example: RGB color selection or multiple DpId states).<br>For multiple DpId states functionality can be regained using rules and captured serial commands from the original firmware.

## Command Usage
The TuyaMCU command value consists of two comma separated parameters: FunctionID and DpId. 
```
TuyaMCU <fnId>,<dpId>
```  
where `<fnId>` is FunctionID and `<dpId>` is the DpId to map the function to.
- `TuyaMCU 11,1` maps Relay1 (FunctionID 11) to DpId 1.

If any existing entry with same `fnId` or `dpId` is already present, it will be updated to the new value.    

Entry is removed when `fnId` or `dpId` is `0`.     

When no parameters are provided `TuyaMCU` prints the current mapped values.    

## [TuyaMCU Configurations](TuyaMCU-Configurations)