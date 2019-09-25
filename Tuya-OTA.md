Landing pages providing [Tuya](http://tuya.com/) equipped devices ([data sheets](https://docs.tuya.com/en/hardware/WiFi-module/wifi-e1s-module.html)) with Tasmota using OTA without soldering.

Tuya devices are sold under several brands - recognizable by that they are out of the box connected by the Tuya Smartphone Apps "[Smart Life](https://play.google.com/store/apps/details?id=com.tuya.smartlife)" or "[Tuya Smart](https://play.google.com/store/apps/details?id=com.tuya.smart)". These devices incorporate different types of [Tuya Wi-Fi modules](http://en.hysiry.com/products.aspx?TypeId=10) internally. 

At this time, [Tuya-Convert](https://github.com/ct-Open-Source/tuya-convert) is the preferred method of flashing Tuya modules via OTA. It is considered the more robust and foolproof process that handles more scenarios and has a higher degree of successful completion.

**Tuya-Convert by default installs `sonoff-basic.bin` in order to have a small enough binary yet provide enough capabilities to initially configure the device. However, this firmware variant is very limited and doesn't support all of Tasmota's features. After Tuya-Convert completes successfully, it is recommended to upgrade to `sonoff.bin` via [OTA update](Upgrade)**

## Compatible devices lists:
* [Tuya-Convert](https://github.com/ct-Open-Source/tuya-convert/wiki/Compatible-devices)
* [TuyOTA](https://github.com/SynAckFin/TuyOTA/wiki)

Some brands using Tuya hardware are:

| Brand      | Devices                      |
|------------|------------------------------|
|Gosund      | plug: SP111, SP1-4, WP3      |
|BlitzWolf   | plug: SHP1, SHP2, SHP6, ...  |
|Lohas       | LED: ZN050EU                 |
|Grefic      | plug                         |
|WAZA        | plug                         |
|EFUN        | plug: SH338A                 |
|KEXIN       | plug: YX-DE02-EU             |
|UNEEDE      | WLAN-switch                  |

(please check before purchasing for yourself)

* [Tuya-Convert](https://github.com/ct-Open-Source/tuya-convert) video walkthrough
* [TuyOTA](https://github.com/SynAckFin/TuyOTA/wiki/Walkthrough) walkthrough
* [Mock Tuya Cloud](https://github.com/kueblc/mocktuyacloud) - A general purpose framework for interacting with Tuya devices without the Tuya operated cloud.
* [Tuya API](https://github.com/codetheweb/tuyapi) - A library for communicating with devices that use the Tuya cloud network.

