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
|**Channel**<BR>*Default: 11*|Wifi Channel|
|**Encryption Key**<BR>128 bits encryption key.<BR>*default: 0x0D0C0A08060402000F0D0B0907050301*|Wifi password|
|**Pairing**<BR>By default the coordinator does not accept new devices unless put in pairing mode. When in pairing mode, it will accept pairing request from any device within range.<BR>*Default: pairing disabled*|WPS|

Due to memory constraints of the CC2530, you can pair only 16 devices to a coordinator ([See details](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator)).

There is an alternative firmware allowing for Zigbee routers to create a mesh network and go beyond 16 devices. This is currently not tested nor supported by Z2T. It may be added later.

## Hardware preparation

Z2T requires a TI CC2530 based boards, flashed with `Z-Stack-firmware` from [Koen Kanters](https://github.com/Koenkk).

**You don't need to buy a CC_DEBUGGER** (usually ~$20). See below to see how to flash CC2530 with ESP8266

**You cannot use any CC2531 based device with Tasmota**, CC2531 only supports USB communication and not Serial.

More specifically, it requires `Z-Stack_Home_1.2`, Type `Default` (not `Source Routing`). Latest CC2530 firmwares can be downloaded [here](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator/Z-Stack_Home_1.2/bin/default).

|Device	|Specificities|
|---|---|
|**[CC2530 with PCB antenna, DL-20](https://www.aliexpress.com/item/32904763478.html)**<BR><img src="https://user-images.githubusercontent.com/49731213/64906161-0e754f00-d6e3-11e9-8947-ea77852994bf.jpg" width="240">|Compact and cheap, but with limited range.|
|**[CC2530 with external antenna](https://www.aliexpress.com/item/33007098493.html)**<BR><img src="https://user-images.githubusercontent.com/49731213/64906209-c0ad1680-d6e3-11e9-8703-71ea36c5be72.jpg" width="240"><BR>or<BR><img src="https://user-images.githubusercontent.com/49731213/64913622-eec24300-d743-11e9-9416-0b19a4cbc3c4.jpg" width="240">|Better range.|
|**[CC2530 with external antenna and CC2591 RF frontend](https://www.aliexpress.com/item/4000118023903.html)**<BR><img src="https://user-images.githubusercontent.com/49731213/64906219-f0f4b500-d6e3-11e9-8cd0-e135af531718.jpg" width="240">|Best range.<BR>Please note you need a specific firmware for CC2591 frontend.|

