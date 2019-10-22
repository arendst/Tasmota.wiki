Landing pages providing [Tuya](http://tuya.com/) equipped devices ([data sheets](https://docs.tuya.com/en/hardware/WiFi-module/wifi-e1s-module.html)) with Tasmota using OTA without soldering.

Tuya devices are sold under several brands - recognizable by that they are out of the box connected by the Tuya Smartphone Apps "[Smart Life](https://play.google.com/store/apps/details?id=com.tuya.smartlife)" or "[Tuya Smart](https://play.google.com/store/apps/details?id=com.tuya.smart)". These devices incorporate different types of [Tuya Wi-Fi modules](http://en.hysiry.com/products.aspx?TypeId=10) internally. 

At this time, [Tuya-Convert](https://github.com/ct-Open-Source/tuya-convert) is the preferred method of flashing Tuya modules via OTA. It is considered the more robust process that handles more scenarios and has a higher degree of successful completion.

**Tuya-Convert by default installs `sonoff-basic.bin`. This firmware variant is very limited and doesn't support all of Tasmota's features. We recommend to use [Sonoff-Tuya](http://thehackbox.org/tasmota/sonoff-tuya.bin) instead off.
This version supports nearly all Tuya devices. There is _**no**_ need for a OTA Upgrade anymore.**

**To ensure Tasmota runs reliable please do execute the command `reset 5` after Tuya-Convert finished and Tasmota is up. Doing this removes fragments left in flash from the original firmware. All needed configurations can be done now.**

Help and troubleshooting for Tuya-Convert is done from [Tuya-Convert Github](https://github.com/ct-Open-Source/tuya-convert/issues)

:warning: Please research your device before purchasing to see if other users have been able to flash the device successfully using these methods.

:warning: :warning: :warning:  
Tuya has begun manufacturing some Wi-Fi modules using a Realtek RTL8710BN Wi-Fi MCU instead of an ESP82xx chip. **Tasmota cannot run on these Realtek chips**.  
:warning: :warning: :warning: 

* [Tuya-Convert](https://github.com/ct-Open-Source/tuya-convert) video walkthrough
* [TuyOTA](https://github.com/SynAckFin/TuyOTA/wiki/Walkthrough) walkthrough
* [Mock Tuya Cloud](https://github.com/kueblc/mocktuyacloud) - A general purpose framework for interacting with Tuya devices without the Tuya operated cloud.
* [Tuya API](https://github.com/codetheweb/tuyapi) - A library for communicating with devices that use the Tuya cloud network.

