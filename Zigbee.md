# Zigbee to Tasmota (Z2T)


> **Page under construction**

> Note: Zigbee to Tasmota is still **experimental** and changing very fast. MQTT messages and commands may change based on users feedbacks, please do not use it for production yet.

## Why another Zigbee project?

There are several excellent open-source Zigbee to MQTT solutions like the widely used [Zigbee2mqtt](https://www.zigbee2mqtt.io/) or [Aqara Hub](https://github.com/Frans-Willem/AqaraHub). Zigbee2mqtt is a comprehensive solution but require at list a Raspberry PI to run it.

Z2T is a lightweight Zigbee solution running on ESP8266, hence easier to deploy in your living room. It is largely inspired from Zigbee2mqtt but it's a complete re-write to make it fit on an ESP8266 (1MB of Flash and 80kB of memory).

## Hardware preparation

Z2T requires a TI CC2530 based boards, flashed with `Z-Stack-firmware` from Koen Kanters. More specifically, it requires `Z-Stack_Home_1.2`, Type `Default` (not `Source Routing`). Latest CC2530 firmwares can be downloaded [here](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator/Z-Stack_Home_1.2/bin/default).