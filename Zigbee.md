# Zigbee to Tasmota (Z2T)


> **:warning: Z2T is under construction :warning:**  
Note: Zigbee to Tasmota is still **experimental** and changing rapidly. MQTT messages and commands may change based on feedback from users. Please do not use it for production yet.

## Why another Zigbee project?

There are several excellent open-source Zigbee to MQTT solutions like the widely used [Zigbee2mqtt](https://www.zigbee2mqtt.io/) or [Aqara Hub](https://github.com/Frans-Willem/AqaraHub). Zigbee2mqtt is a comprehensive solution but requires at least a Raspberry Pi to run it.

Z2T is a lightweight Zigbee solution running on an ESP82xx Wi-Fi chip. Hence it is easier to deploy in your living room or around your home. It is largely inspired from Zigbee2mqtt but it's a complete rewrite to make it fit on an ESP82xx with 80kB of RAM and only 1MB of flash memory.

## Zigbee primer

Before using Zigbee, you need to understand a few concepts. To make then simpler, I tried to compare to their Wifi equivalent (or sort of).

|Zigbee concept|Wifi equivalent|
|---|---|
|**Zigbee coordinator**<BR>The coordinator is responsible for selecting the channel, PAN ID, security policy, and stack profile for a network. Tasmota will act as a coordinator.<BR>You can have multiple coordinators as long as they have different PanIds.|Wifi Access Point.|
|**PanID**<BR>(Personal Area Network IDentifier)<BR>This parameter is unique in a Zigbee network. The PanId is a 16 bits integer.<BR>*Default: 0x1A63*|SSID (name of the Wifi network)|
|**ShortAddr**<BR>Address of the device on the Zigbee network. This address is randomly assigned when the devices first connects to the coordinator. Coordinator has address 0x0000.<BR>You need to track which device has which address, there is no "Friendly Name" mechanism currently, this could be added in the future.|IP address|
|**IEEEAddr**<BR>Device hardware address, 64 bits, it is unique per device and factory assigned.|MAC address|
|**Channel** 11-26<BR>*Default: 11*|Wifi Channel|
|**Encryption Key**<BR>128 bits encryption key.<BR>*default: 0x0D0C0A08060402000F0D0B0907050301*|Wifi password|
|**Pairing**<BR>By default the coordinator does not accept new devices unless put in pairing mode. When in pairing mode, it will accept pairing request from any device within range.<BR>*Default: pairing disabled*|WPS|

Due to memory constraints of the CC2530, you can pair only 16 devices to a coordinator ([See details](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator)).

There is an alternative firmware allowing for Zigbee routers to create a mesh network and go beyond 16 devices. This is currently not tested nor supported by Z2T. It may be added later.

## Connection between ESP8266 and CC2530

Connection uses 115200 baud serial connection, hence you need to configure 2 GPIOs: Zigbee TX + Zigbee RX.

It is best to use Hadrware Serial (GPIO1 + GPIO3) for high speed serial. Since TasmotaSerial 2.4.x, PR #6377, software serial is reliable enough to allow any GPIO to be used.

If you set up your ESP8266 as described in the flashing section, GPIO4, GPIO5, GPIO12, GPIO14 are already used.

I recommend to use the following:

- `GPIO13` for `Zigbee RX (166)` connected to `CC_TXD` aka `P0_3`
- `GPIO15` for `Zigbee TX (165)` connected to `CC_RXD` aka `P0_2`

<img src="https://user-images.githubusercontent.com/49731213/64920989-ec043400-d7bd-11e9-8f5c-74ece5c4e26c.jpg" width="240">

## Running Z2T

Z2T is still in early phase, logging is set to verbose mode to ease any reporting or debugging. It should become less verbose in the future.

Pre-requisites:

- Have your CC2530 flashed with adequate firmware
- Connect CC2530 and ESP8266
- Compile Tasmota with `#define USE_ZIGBEE` either in `sonoff/my_user_config.h` or `sonoff/user_config_override.h`
- Use a custom template `Module 0` with **Zigbee Tx (165)** and **Zigbee Rx (166)** assigned to the corresponding GPIOs.

After the Tasmota boot, Z2T will wait for 15 seconds before initializing CC2530. This time allows for Wifi and MQTT connection (hopefully).

Normal boot looks like:

```
12:48:05 MQT: tele/sonoff/Zigbee_home/INFO3 = {"RestartReason":"External System"}
12:48:12 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeStatus":{"code":1,"message":"Booting"}}
12:48:12 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"410000"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:14","ZigbeeZNPReceived":"4180020200020603"}
12:48:14 ZIG: checking device configuration
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2108000F00"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:14","ZigbeeZNPReceived":"6108000155"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2102"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:14","ZigbeeZNPReceived":"61020200020603901534010200000000"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeStatus":{"code":50,"MajorRel":2,"MinorRel":6,"MaintRel":3,"Revision":20190608}}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"260483"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:14","ZigbeeZNPReceived":"6604008302631A"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"26042D"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:14","ZigbeeZNPReceived":"6604002D08CCCCCCCCCCCCCCCC"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"260484"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:14","ZigbeeZNPReceived":"660400840400080000"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"260462"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:14","ZigbeeZNPReceived":"660400621001030507090B0D0F00020406080A0C0D"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"260463"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:14","ZigbeeZNPReceived":"660400630100"}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeStatus":{"code":3,"message":"Configured, starting coordinator"}}
12:48:14 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"25406400"}
12:48:15 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:15","ZigbeeZNPReceived":"654000"}
12:48:15 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:15","ZigbeeZNPReceived":"45C009"}
12:48:15 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2700"}
12:48:15 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:15","ZigbeeZNPReceived":"6700006FF09D19004B12000000070901208F"}
12:48:15 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeStatus":{"code":51,"IEEEAddr":"00124B00199DF06F","ShortAddr":"0x0000","DeviceType":7,"DeviceState":9,"NumAssocDevices":1,"AssocDevicesList":["0x8F20"]}}
12:48:15 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"250200000000"}
12:48:15 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:15","ZigbeeZNPReceived":"650200"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:16","ZigbeeZNPReceived":"4582000000000000408F000050A0000100A00000"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"250500000000"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:16","ZigbeeZNPReceived":"650500"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:16","ZigbeeZNPReceived":"4585000000000000"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2400010401050000000000"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:16","ZigbeeZNPReceived":"640000"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"24000B0401050000000000"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:16","ZigbeeZNPReceived":"640000"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"250500000000"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:16","ZigbeeZNPReceived":"650500"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:16","ZigbeeZNPReceived":"45850000000000020B01"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"25360200000000"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:16","ZigbeeZNPReceived":"653600"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:16","ZigbeeZNPReceived":"45CB00"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:48:16","ZigbeeZNPReceived":"45B6000000"}
12:48:16 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeStatus":{"code":0,"message":"Started"}}
12:48:16 ZIG: zigbee device ready, listening...
```

When you first run your CC2530, you will see additional steps to configure the device:

```
12:52:47 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeStatus":{"code":1,"message":"Booting"}}
12:52:47 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"410000"}
12:52:49 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:49","ZigbeeZNPReceived":"4180020200020603"}
12:52:49 ZIG: checking device configuration
12:52:49 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2108000F00"}
12:52:49 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:49","ZigbeeZNPReceived":"61080200"}
12:52:49 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeStatus":{"code":2,"message":"Reseting configuration"}}
12:52:49 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2605030102"}
12:52:49 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:49","ZigbeeZNPReceived":"660500"}
12:52:49 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"410000"}
12:52:51 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:51","ZigbeeZNPReceived":"4180020200020603"}
12:52:51 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"26058302631A"}
12:52:51 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:51","ZigbeeZNPReceived":"660500"}
12:52:51 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"26052D08CCCCCCCCCCCCCCCC"}
12:52:51 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:51","ZigbeeZNPReceived":"660500"}
12:52:51 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2605840400080000"}
12:52:51 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:51","ZigbeeZNPReceived":"660500"}
12:52:51 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2605870100"}
12:52:51 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:51","ZigbeeZNPReceived":"660500"}
12:52:51 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2605621001030507090B0D0F00020406080A0C0D"}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:51","ZigbeeZNPReceived":"660500"}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2605630100"}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:52","ZigbeeZNPReceived":"660500"}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"210901010020FFFFFFFFFFFFFFFF5A6967426565416C6C69616E636530390000000000000000"}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:52","ZigbeeZNPReceived":"610900"}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"26058F0101"}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:52","ZigbeeZNPReceived":"660500"}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2107000F01000100"}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:52","ZigbeeZNPReceived":"610709"}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2109000F000155"}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:52","ZigbeeZNPReceived":"610900"}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeStatus":{"code":3,"message":"Configured, starting coordinator"}}
12:52:52 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"25406400"}
12:52:53 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:53","ZigbeeZNPReceived":"654001"}
12:52:53 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:53","ZigbeeZNPReceived":"45C008"}
12:52:53 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:53","ZigbeeZNPReceived":"45C008"}
12:52:54 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:54","ZigbeeZNPReceived":"45C008"}
12:52:54 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:54","ZigbeeZNPReceived":"45C008"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:55","ZigbeeZNPReceived":"45C009"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2700"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:55","ZigbeeZNPReceived":"6700006FF09D19004B12000000070900"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeStatus":{"code":51,"IEEEAddr":"00124B00199DF06F","ShortAddr":"0x0000","DeviceType":7,"DeviceState":9,"NumAssocDevices":0}}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"250200000000"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:55","ZigbeeZNPReceived":"650200"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:55","ZigbeeZNPReceived":"4582000000000000408F000050A0000100A00000"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"250500000000"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:55","ZigbeeZNPReceived":"650500"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:55","ZigbeeZNPReceived":"4585000000000000"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"2400010401050000000000"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:55","ZigbeeZNPReceived":"640000"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"24000B0401050000000000"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:55","ZigbeeZNPReceived":"640000"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"250500000000"}
12:52:55 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:55","ZigbeeZNPReceived":"650500"}
12:52:56 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:56","ZigbeeZNPReceived":"45850000000000020B01"}
12:52:56 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeZNPSent":"25360200000000"}
12:52:56 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:56","ZigbeeZNPReceived":"653600"}
12:52:56 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:56","ZigbeeZNPReceived":"45CB00"}
12:52:56 MQT: tele/sonoff/Zigbee_home/RESULT = {"Time":"2019-09-15T12:52:56","ZigbeeZNPReceived":"45B6000000"}
12:52:56 MQT: tele/sonoff/Zigbee_home/RESULT = {"ZigbeeStatus":{"code":0,"message":"Started"}}
12:52:56 ZIG: zigbee device ready, listening...
```

You can also force a complete reconfiguration of your CC2530 with the following command, and reboot:

```ZigbeeZNPSend 2112000F0100```


## Using Z2T

### Z2T Status

How to make sure Z2T started correctly? Z2T sends several `ZigbeeStatus` to inform the MQTT host about initialization:

Ex: ```{"ZigbeeStatus":{"code":1,"message":"Booting"}}```

- `code` contains a numeric code about the status message
  - `0`: initialization complete, **Z2T is running normally**
  - `1`: booting
  - `2`: resetting CC2530 configuration
  - `3`: starting Zigbee coordinator
  - `20`: disabling Permit Join
  - `21`: allowing Permit Join for 60 seconds
  - `22`: allowing Permit Join until next boot
  - `50`: reporting CC2530 firmware version
  - `51`: reporting CC2530 device information and associated devices
  - `98`: error, unsupported CC2530 firmware
  - `99`: general error, **Z2T was unable to start**
- `message` (optional) a human-readble message
- other fields depending on the reporting message (code=50 or code=51)

### Permit Join

By default and for security reasons, the Zigbee coordinator does not accept new devices. To allow the pairing of new devices, use one of the following commands:

- `ZigbeePermitJoin 1`: enables pairing for 60 seconds
- `ZigbeePermitJoin 99`: enables pairing until next boot

Then put your device into pairing mode, usually pressing a button for more than 5 seconds.

To stop pairing, use:

- `ZigbeePermitJoin 0`

### Reading sensors

Sensors messages are published in MQTT when they are received from the Zigbee device. There is currently no debouncing nor cache, contrary to Zigbee2MQTT.

Example, [Xiamoi Lumi Weather](https://www.aliexpress.com/item/32876734250.html)
<img src="https://user-images.githubusercontent.com/49731213/64921315-3a1b3680-d7c2-11e9-94a1-32e6ac6d4e72.jpg"  width="140">


First put Tasmota into Pairing Mode with `ZigbeePermitJoin` command above. Press 5 seconds on the Lumi Weather button to do the pairing. You will see message as follows:

This device publishes sensor values roughly every hour or when a change occurs. You can also force an update pressing the device's button. It sends two kinds of message, either 3x standard Zigbee messages, or a single proprietary message containing all sensor values.

Examples:

```
MQT: tele/sonoff/Zigbee_home/RESULT = {"0x8F20":{"Humidity":23.47}}
MQT: tele/sonoff/Zigbee_home/RESULT = {"0x8F20":{"Temperature":59.85}}
MQT: tele/sonoff/Zigbee_home/RESULT = {"0x8F20":{"Pressure":1005,"PressureUnit":"hPa"}}
MQT: tele/sonoff/Zigbee_home/RESULT = {"0x8F20":{"Temperature":23.47,"Humidity":58.97,"Pressure":1005.8,"PressureUnit":"hPa","Voltage":3.005,"Battery":100}}
MQT: tele/sonoff/Zigbee_home/RESULT = {"0x8F20":{"ModelId":"lumi.weather"}}
```

`"0x8F20"` is the ShortAddress of the sensor.

Here are the supported values:


|Field name|Value|
|---|---|
|`Humidity`|Humidity in percentage (float)|
|`Pressure` and `PressureUnit`|Atmospheric pressure (float) and unit (string)<BR>Currently only `hPa` (aka mbar) is supported|
|`Temperature`|Temperature in Celsius (float)|
|`Voltage`|Battery voltage (float)|
|`Battery`|Battery charge in percentage (integer)|
|`ModelId`|Model name of the Zigbee device (string)<BR>Ex: `lumi.weather`|



## Hardware preparation

Z2T requires a TI CC2530 based boards, flashed with `Z-Stack-firmware` from [Koen Kanters](https://github.com/Koenkk).

**You don't need to buy a CC_DEBUGGER** (usually ~$10). See below to see how to flash CC2530 with ESP8266

**You cannot use any CC2531 based device with Tasmota**, CC2531 only supports USB communication and not Serial.

More specifically, it requires `Z-Stack_Home_1.2`, Type `Default` (not `Source Routing`). Latest CC2530 firmwares can be downloaded [here](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator/Z-Stack_Home_1.2/bin/default).

|Device	|Specificities|
|---|---|
|**[CC2530 with PCB antenna, DL-20](https://www.aliexpress.com/item/32904763478.html)**<BR><img src="https://user-images.githubusercontent.com/49731213/64906161-0e754f00-d6e3-11e9-8947-ea77852994bf.jpg" width="240">|Compact and cheap, but with limited range.|
|**[CC2530 with external antenna](https://www.aliexpress.com/item/33007098493.html)**<BR><img src="https://user-images.githubusercontent.com/49731213/64906209-c0ad1680-d6e3-11e9-8703-71ea36c5be72.jpg" width="240"><BR>or<BR><img src="https://user-images.githubusercontent.com/49731213/64913622-eec24300-d743-11e9-9416-0b19a4cbc3c4.jpg" width="240">|Better range.|
|**[CC2530 with external antenna and CC2591 RF frontend](https://www.aliexpress.com/item/4000118023903.html)**<BR><img src="https://user-images.githubusercontent.com/49731213/64906219-f0f4b500-d6e3-11e9-8cd0-e135af531718.jpg" width="240">|Best range.<BR>Please note you need a specific firmware for CC2591 frontend.|

## How to Flash CC2530

There are many tutorials on how to flash a CC2530, they usually require you to buy a [CC_DEBUGGER](https://fr.aliexpress.com/item/32869263224.html). You can use an ESP8266 to flash the CC2530, so you don't need to buy a CC_DEBUGGER.

Flashing with a Wemos D1 Mini or equivalent is well described in [this blog post](https://www.zigbee2mqtt.io/information/alternative_flashing_methods.html), using `CCLib`.

To simplify the process, here is a ready to use fork of CCLib: [https://github.com/s-hadinger/CCLib](https://github.com/s-hadinger/CCLib)

For the flashing process, you need to configure and connect 4 GPIO:


- `GPIO4` connected to `CC_DC` aka `P2_2` or `Debug Clock`
- `GPIO5` connected to `CC_RST`
- `GPIO12`connected to `CC_DD_I` aka `P2_1` or `Debug Data`
- `GPIO14`connected to `CC_DD_I` aka `P2_1` or `Debug Data`

Note: `GPIO12` and `GPIO14` are shorted, this is normal!

> Initially CCLib was meant to use 5V Arduino devices and required a level shifter with resistors. When using ESP8266, you can just short both pins. (there should be a way to save a GPIO by patching CCLib, I just don't have time to look at it)


For convenience, ready to use firmwares are provided, just unzip them and select the right one: `CC2530`, `CC2530 + CC2591` or `CC2530 + CC2592`.

Make sure you have Python 2.7 installed and install pyserial 3.0.1: `pip install pyserial==3.0.1`

Before flashing, check the connectivity:

```python Python/cc_info.py -p <serial_port>```

Example of result:

```
INFO: Found a CC2530 chip on /dev/cu.usbserial-xxxx

Chip information:
      Chip ID : 0xa524
   Flash size : 16 Kb
    Page size : 2 Kb
    SRAM size : 1 Kb
          USB : No

Device information:
 IEEE Address : 000000000000
           PC : 0000

Debug status:
 [ ] CHIP_ERASE_BUSY
 [ ] PCON_IDLE
 [X] CPU_HALTED
 [ ] PM_ACTIVE
 [ ] HALT_STATUS
 [X] DEBUG_LOCKED
 [X] OSCILLATOR_STABLE
 [ ] STACK_OVERFLOW

Debug config:
 [ ] SOFT_POWER_MODE
 [ ] TIMERS_OFF
 [ ] DMA_PAUSE
 [ ] TIMER_SUSPEND
```

To flash the firmware, use the following command: (flashing takes \~1 hours)

```python Python/cc_write_flash.py -e -p /dev/cu.usbserial-1420 -i Bin/CC2530_DEFAULT_20190608_CC2530ZNP-Prod.hex```

```
INFO: Found a CC2530 chip on /dev/cu.usbserial-xxxx

Chip information:
      Chip ID : 0xa524
   Flash size : 256 Kb
    Page size : 2 Kb
    SRAM size : 8 Kb
          USB : No
Sections in Bin/CC2530_DEFAULT_20190608_CC2530ZNP-Prod.hex:

 Addr.    Size
-------- -------------
 0x0000   8176 B 
 0x1ff6   10 B 
 0x3fff0   1 B 
 0x2000   239616 B 

This is going to ERASE and REPROGRAM the chip. Are you sure? <y/N>:  y

Flashing:
 - Chip erase...
 - Flashing 4 memory blocks...
 -> 0x0000 : 8176 bytes 
    Progress 100%... OK
 -> 0x1ff6 : 10 bytes 
    Progress 100%... OK
 -> 0x3fff0 : 1 bytes 
    Progress 100%... OK
 -> 0x2000 : 239616 bytes 
    Progress 100%... OK

Completed
```
