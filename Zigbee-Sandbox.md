Sandbox for wiki commands


<a id="tb-zigbee">Command|Parameters
-|-
ZigbeePermitJoin<a id="ZigbeePermitJoin"></a>|Enables or disables pairing of new devices, see below.<BR><BR>`ZigbeePermitjoin 1` enables pairing for 60 seconds<BR>`ZigbeePermitJoin 99` enables pairing until next boot<BR>`ZigbeePermitJoin 0` disables pairing<BR><BR>Keep in mind that leaving your Zigbee network open to PermitJoin will allow any Zigbee device to connect, and retrieve your network encryption key, potentially leading to a compromise of your Zigbee network.
ZigbeeSend<a id="ZigbeeSend"></a>|`ZigbeeSend { "Device":"<shortaddr>", "Endpoint":"<endpoint>", "Send":{"<sendcmd>":<sendparam>} }`<BR><BR>`<shortaddr>` the short address of the Zigbee device on the network.<BR>`<endpoint>` the target endpoint on the device (see below how to know the correct endpoint)<BR>`"<sendcmd>":<sendparam>` the actual command and parameters to send (see below)<BR><BR>Ex:<BR>`ZigbeeSend { "Device":"0x1234", "Endpoint":"0x03", "Send":{"Power":"on"} }`<BR><BR>Note: there is a low-level variant of `ZigbeeSend` if you need to send a specific or unsupported message, see below.
ZigbeeProbe<a id="ZigbeeProbe"></a>|`ZigbeeProbe <shortaddr>` probes the device to get additional information on the Zigbee device, including its IEEEaddress, its vendor and model names, its endpoints and supported clusters per endpoint. You can use `ZigbeeStatus` to read all the devices information.<BR>`ZigbeeProbe` is automatically done when a new device connects, it may only needed after a reboot of Tasmota. Battery powered Zigbee devices cannot generally be probed because they are most of the time in sleep mode.<BR><BR>Ex: `ZigbeeProbe 0x1234`
ZigbeeReset<a id="ZigbeeReset"></a>|Does a factory reset and reconfiguration of the CC2530. Warning: you will need to re-pair all Zigbee devices<BR><BR>Ex: `ZigbeeReset 1`
ZigbeeStatus<a id="ZigbeeStatus"></a>|`ZigbeeStatus<x> <y>`: <x> level of details, <y> (optional) device number inspect or all devices if unspecified<BR><BR>`ZigbeeStatus1` shows the list of all Zigbee devices seen on the network until last boot, with their short address and friendly name.<BR>`ZigbeeStatus2` adds Manufacturer ID and Model ID of each devices<BR>`ZigbeeStatus3` adds list of endpoints of each device and the clusterIds supported in each endpoint.<BR><BR>As the return value can exceed the maximum result size and be truncated, you can ask data for a specific devices (count starting at 1). Ex: `ZigbeeStatus3 1` requests information for device number 1.
**Low level commands**
ZigbeeRead<a id="ZigbeeZCLSend"></a>|`ZigbeeRead { "Device":"<shortaddr>", "endpoint":"<endpoint>", "cluster":"<cluster>", "read":[<attrlist>] }`<BR>Read remote attributes on a Zigbee device><BR><BR>`<shortaddr>` the short address of the Zigbee device on the network.<BR>`<endpoint>` the target endpoint on the device (see below how to know the correct endpoint)<BR>`<cluster>` the cluster number of the attributes<BR>`<attrlist>` the array of all the requested attributes<BR><BR>Ex: `ZigbeeRead { "device":"0x69CF", "endpoint":"0x03", "cluster":"0x0006", "read":["0x0000"] }` reads the Power status of an OSRAM Plug.
ZigbeeZCLSend<a id="ZigbeeZCLSend"></a>|**Do not use unless you know exactly what you are doing.**<BR>Send a raw ZCL message to a Zigbee device. This is a low-level command, and requires to manually build the ZCL parameters. Most common usage will be provided as high-level functions.

#### ZigbeeSend

**How to know the target device endpoint for a command**
If the device was successfully probed (at pairing time or using `ZigbeeProbe`), you can use the `ZigbeeStatus2` command to see all the endpoints and ZCL clusters supported.

Ex, for OSRAM Zigbee plug:

```{"Device":"0x69CF","IEEEAddr":"0000000000000000","ModelId":"Plug 01","Manufacturer":"OSRAM","Endpoints":{"0x03":{"ProfileId":"0xC05E","ProfileIdName":"ZigBee Light Link","ClustersIn":["0x1000","0x0000","0x0003","0x0004","0x0005","0x0006","0x0B04","0xFC0F"],"ClustersOut":["0x0019"]}}}```

The message above shows that the device supports only one endpoint `0x03` which accepts messages (`ClustersIn`) for clusters `"0x1000","0x0000","0x0003","0x0004","0x0005","0x0006","0x0B04","0xFC0F"`.

If probing was successful, Tasmota will automatically find the right endpoint. However, if the device was not probed, you need to specificy the endpoint. It is always better to explicitly add the endpoint number if you know it.

Ex:

Device|Endpoint
-|-
OSRAM Plug|`0x03`
Philips Hue Bulb|`0x0B`

**Supported Zigbee Commands**

Send=<cmd>|Parameters|Cluster
-|-|-
Power|`1\|true\|"true"\|"on"`: On<BR>`0\|false\|"false"\|"off"`: Off<BR>`2\|"Toggle"`: Toggle|0x0006
Dimmer|`0..254`: Dimmer value<BR>255 is normally considered as invalid, and may be converted to 254|0x0008
Dimmer+|`null`: no parameter. Increases dimmer by 10%|0x0008
Dimmer-|`null`: no parameter. Decreases dimmer by 10%|0x0008
DimmerStop|`null`: no parameter. Stops any running increase of decrease of dimmer.|0x0008
ResetAlarm|`<alarmcode>,<clusterid>`: (to be documented later)|0x0009
ResetAllAlarms|`null`: no parameter, (to be documented later)|0x0009
Hue|`0..254`: change Hue value|0x0300
Sat|`0..254`: change Sat value|0x0300
HueSat|`0..254,0..254`: change both Hue and Sat values|0x0300
Color|`0..65534,0..65534`: change the color using [x,y] coordinates|0x0300
CT|`0..65534`: change the white color-temperature in Mireds|0x0300
Shutter|`0..254`: send any Shutter command (prefer the commands below)|0x0102
ShutterOpen|`null`: no parameter, open shutter|0x0102
ShutterClose|`null`: no parameter, close shutter|0x0102
ShutterStop|`null`: no parameter, stop shutter movement|0x0102
ShutterLift|`0..100`: move shutter to a specific position in percent<BR>`0`%=open, `100`%=closed|0x0102
ShutterTilt|`0..100`: move the shutter to the specific tilt position in percent|0x0102

Examples:

**OSRAM Plug**

```
ZigbeeSend { "device":"0x69CF", "endpoint":"0x03", "send":{"Power":"On"} }
ZigbeeSend { "device":"0x69CF", "endpoint":"0x03", "send":{"Power":1} }
ZigbeeSend { "device":"0x69CF", "endpoint":"0x03", "send":{"Power":false} }
ZigbeeSend { "device":"0x69CF", "endpoint":"0x03", "send":{"Power":"Toggle"} }
```

Read the On/Off status: (all three commands below are synonyms)

```
ZigbeeRead { "device":"0x69CF", "endpoint":"0x03", "cluster":"0x0006", "read":"0x0000" }
ZigbeeRead { "device":"0x69CF", "endpoint":"0x03", "cluster":"0x0006", "read":["0x0000"] }
ZigbeeRead { "device":"0x69CF", "endpoint":3, "cluster":6, "read":0 }
```

**Philips Hue bulb**

```
ZigbeeSend { "device":"0x3D82", "endpoint":"0x0B", "send":{"Power":"Off"} }
ZigbeeSend { "device":"0x3D82", "endpoint":"0x0B", "send":{"Dimmer":128} }
ZigbeeSend { "device":"0x3D82", "endpoint":"0x0B", "send":{"Dimmer":254} }
ZigbeeSend { "device":"0x3D82", "endpoint":"0x0B", "send":{"Dimmer":0} }
```