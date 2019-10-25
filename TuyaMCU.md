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
## Identification of FunctionIDs and DpIds	

As mentioned, the hardware is controlled by an MCU. The Wi-Fi module sends commands to MCU over serial to control the hardware. Each hardware component has a DpId which can have different functions on each model. See [this list](tuya-protocols) for *possible* combinations.	

We need to identify these DpIds:	

1. Go to `Configure` -> `Console` option in Tasmota web interface.	
2. Use command `weblog 4` to enable verbose logging in web interface.	
3. Observe the log. After every 9-10 seconds you should see log messages such as:	
   ```	
   TYA: Heartbeat	
   TYA: RX Packet: "55aa0107000501010001000f"	
   TYA: FnId=0 is set for dpId=1	
   TYA: RX Packet: "55aa01070005020100010010"	
   TYA: FnId=0 is set for dpId=2	
   TYA: RX Packet: "55aa01070005030100010011"	
   TYA: FnId=0 is set for dpId=3	
   TYA: RX Packet: "55aa01070005040100010012"	
   TYA: FnId=0 is set for dpId=4	
   TYA: RX Packet: "55aa0107000807020004000000001c"	
   TYA: FnId=0 is set for dpId=7	
   TYA: RX Packet: "55aa0107000808020004000000001d"	
   TYA: FnId=0 is set for dpId=8	
   TYA: RX Packet: "55aa0107000809020004000000001e"	
   TYA: FnId=0 is set for dpId=9	
   TYA: RX Packet: "55aa010700080a020004000000001f"	
   TYA: FnId=0 is set for dpId=0	
   TYA: RX Packet: "55aa0107000865020004000000007a"	
   TYA: FnId=0 is set for dpId=101	
   TYA: RX Packet: "55aa0107000866020004000000007b"	
   TYA: FnId=0 is set for dpId=102	
   TYA: RX Packet: "55aa0107000867020004000000007c"	
   TYA: FnId=0 is set for dpId=103	
   TYA: RX Packet: "55aa0107000868020004000009870d"	
   TYA: FnId=0 is set for dpId=104	
   ```	

4. The function ids are printed as `TYA: FnId=0 is set for dpId=XXX` We will use these `XXX` ids in the guide ahead	

## [TuyaMCU Configurations](TuyaMCU-Configurations)