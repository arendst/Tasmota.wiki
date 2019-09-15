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
