# Zigbee to Tasmota (Z2T)


> **:warning: Z2T is under construction :warning:**  
Note: Zigbee to Tasmota is still **experimental** and changing rapidly. MQTT messages and commands may change based on feedback from users. Please do not use it for production yet.

## Why another Zigbee project?

There are several excellent open-source Zigbee to MQTT solutions like the widely used [Zigbee2mqtt](https://www.zigbee2mqtt.io/) or [Aqara Hub](https://github.com/Frans-Willem/AqaraHub). Zigbee2mqtt is a comprehensive solution but requires at least a Raspberry Pi to run it.

Z2T is a lightweight Zigbee solution running on an ESP82xx Wi-Fi chip. Hence it is easier to deploy in your living room or around your home. It is largely inspired from Zigbee2mqtt but it's a complete rewrite to make it fit on an ESP82xx with 80kB of RAM and only 1MB of flash memory.

## Hardware preparation

`Z2T` requires a TI CC2530 based Zigbee adapter board flashed with `Z-Stack-firmware` from Koen Kanters. More specifically, it requires `Z-Stack_Home_1.2`, `DEFAULT` type (not `SOURCE_ROUTING`). The latest CC2530 firmware binaries can be downloaded [here](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator/Z-Stack_Home_1.2/bin/default).

|Device	|Specificities|
|---|---|
|[**CC2530 with PCB antenna**](https://www.aliexpress.com/item/32935250268.html?spm=a2g0s.12269583.0.0.77161793yYnRqm)<BR><img src="https://user-images.githubusercontent.com/49731213/64906161-0e754f00-d6e3-11e9-8947-ea77852994bf.jpg" width="240">|Compact and cheap, but with limited range.|
|**CC2530 with external antenna**<BR><img src="https://user-images.githubusercontent.com/49731213/64906209-c0ad1680-d6e3-11e9-8703-71ea36c5be72.jpg" width="240">|Better range.|
|**CC2530 with external antenna and CC2591 RF frontend**<BR><img src="https://user-images.githubusercontent.com/49731213/64906219-f0f4b500-d6e3-11e9-8cd0-e135af531718.jpg" width="240">|Best range, more expensive.<BR><BR>Please note that you need a specific firmware binary for the CC2591 frontend.|
