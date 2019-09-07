There are many available features programmed into Tasmota. Not all devices need all of the available features. ESP based devices have a limited amount of memory available. To ensure that there is enough memory available to flash the firmware, it is best to keep the total size as small as possible, and definitely under 625K total to ensure OTA updates are possible. For this reason, Tasmota makes available the ability to create different firmware binary files to suit each particular device's requirements (e.g., sensors) and each application's needs (e.g., Rules, Timers, etc.). Once features such as support for sensors, rules, timers, etc. is compiled into the firmware binary, the features themselves can be configured at run-time, or, for some features, configured at compile time as well.

Many times one just needs to download a pre-compiled binary and perform the necessary run-time configuration. It is not necessary to compile your own binary if these pre-compiled builds meet your needs. These available files provide a simpler approach to get up and going with Tasmota quickly.

The binary files available on [GitHub](https://github.com/arendst/Sonoff-Tasmota/releases) are for the current master release version only. These master release binaries are also available from the [OTA server](http://thehackbox.org/tasmota/release/). However, the latest development branch code binaries are only available from the [OTA server](http://thehackbox.org/tasmota/).

Features that are not available in any release build have to be enabled in source code and compiled yourself. If you opt to self-compile your own binary file(s), you must ensure that the appropriate feature `DEFINE` variable is defined in `user_config_override.h` in order for that code to be compiled into your binary.

| Feature or Sensor     | minimal | basic | classic | sonoff | knx  | sensors | display 
|-------------------|---------|-------|---------|--------|------|---------|---------
| LANGUAGE en-GB     | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| WPS               | - | - | ✓ | - | - | - | - | 
| SMARTCONFIG       | - | - | ✓ | - | - | - | - | 
| ARDUINO_OTA       | - | - | - | - | - | - | - |
| DOMOTICZ          | - | - | ✓ | ✓ | ✓ | ✓ | - | 
| HOME_ASSISTANT    | - | - | - | ✓ | ✓ | ✓ | - | 
| MQTT_TLS          | - | - | - | - | - | - | - |
| KNX               | - | - | - | - | ✓ | - | - |
| WEBSERVER         | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 
| EMULATION         | - | ✓ | ✓ | ✓ | - | ✓ | - | 
| DISCOVERY         | - | - | ✓ | ✓ | ✓ | ✓ | ✓ | 
| WEBSERVER_ADVERTISE| - | - | ✓ | ✓ | ✓ | ✓ | ✓ |
| MQTT_DISCOVERY| - | - | ✓ | ✓ | ✓ | ✓ | ✓ |
| TIMERS            | - | ✓ | - | ✓ | ✓ | ✓ | ✓ |
| TIMERS_WEB        | - | ✓ | - | ✓ | ✓ | ✓ | ✓ |
| SUNRISE           | - | ✓ | - | ✓ | ✓ | ✓ | ✓ |
| RULES             | - | ✓ | - | ✓ | ✓ | ✓ | ✓ |
| EXPRESSION        | - | - | - | - | - | - | - |
|**Feature or Sensor**     | **minimal** | **basic** | **classic** | **sonoff** | **knx**  | **sensors** | **display**
| ADC_VCC           | ✓ | ✓ | ✓ | ✓ | ✓ | - | ✓ |
| DS18B20           | - | - | - | - | - | - | - | 
| DS18x20           | - | - | ✓ | ✓ | ✓ | ✓ | ✓ | 
| DS18x20_LEGACY    | - | - | - | - | - | - | - | 
| I2C               | - | - | - | ✓ | ✓ | ✓ | ✓ |
| SHT               | - | - | - | ✓ | ✓ | ✓ | ✓ |
| HTU               | - | - | - | ✓ | ✓ | ✓ | ✓ |
| BMP               | - | - | - | ✓ | ✓ | ✓ | ✓ |
| BME680            | - | - | - | - | - | ✓ | - |
| BH1750            | - | - | - | ✓ | ✓ | ✓ | ✓ |
| VEML6070          | - | - | - | - | - | ✓ | - |
| ADS1115           | - | - | - | - | - | ✓ | - |
| ADS1115_I2CDEV    | - | - | - | - | - | - | - |
| INA219            | - | - | - | - | - | ✓ | - |
| SHT3X             | - | - | - | ✓ | ✓ | ✓ | ✓ |
| TSL2561           | - | - | - | - | - | ✓ | - |
| MGS               | - | - | - | - | - | ✓ | - |
| SGP30             | - | - | - | ✓ | ✓ | ✓ | ✓ |
| SI1145            | - | - | - | - | - | - | - |
|**Feature or Sensor**     | **minimal** | **basic** | **classic** | **sonoff** | **knx**  | **sensors** | **display**
| LM75AD            | - | - | - | ✓ | ✓ | ✓ | ✓ |
| APDS9960          | - | - | - | - | - | - | - |
| MCP230xx          | - | - | - | - | - | - | - |
| PCA9685           | - | - | - | - | - | - | - |
| MPR121            | - | - | - | - | - | - | - |
| CCS811            | - | - | - | - | - | - | - |
| MPU6050           | - | - | - | - | - | - | - |
| DS3231            | - | - | - | - | - | - | - |
| MGC3130           | - | - | - | - | - | - | - |
| MAX44009          | - | - | - | - | - | - | - |
| SCD30             | - | - | - | - | - | ✓ | - |
| SPI               | - | - | - | - | - | - | ✓ |
| MHZ19             | - | - | - | ✓ | ✓ | ✓ | ✓ |
| SENSEAIR          | - | - | - | ✓ | ✓ | ✓ | ✓ |
| PMS5003           | - | - | - | ✓ | ✓ | ✓ | ✓ |
| NOVA_SDS          | - | - | - | ✓ | ✓ | ✓ | ✓ |
| ENERGY_SENSOR     | - | ✓ | ✓ | ✓ | ✓ | ✓ | - | 
| PZEM004T          | - | - | - | ✓ | ✓ | ✓ | - |
| PZEM_AC           | - | - | - | ✓ | ✓ | ✓ | - |
|**Feature or Sensor**     | **minimal** | **basic** | **classic** | **sonoff** | **knx**  | **sensors** | **display**
| PZEM_DC           | - | - | - | ✓ | ✓ | ✓ | - |
| MCP39F501         | - | ✓ | - | ✓ | ✓ | ✓ | - |
| SERIAL_BRIDGE     | - | - | - | ✓ | ✓ | ✓ | ✓ | 
| SDM120            | - | - | - | - | - | ✓ | - |
| SDM630            | - | - | - | - | - | ✓ | - |
| MP3_PLAYER        | - | - | - | - | - | ✓ | - |
| TUYA_DIMMER       | - | ✓ | - | ✓ | ✓ | ✓ | ✓ |
| ARMTRONIX_DIMMERS | - | ✓ | - | ✓ | ✓ | ✓ | ✓ |
| PS_16_DZ          | - | ✓ | - | ✓ | ✓ | ✓ | ✓ |
| AZ7798            | - | - | - | - | - | - | - |
| PN532_HSU         | - | - | - | - | - | ✓ | - |
| IR_REMOTE         | - | - | - | ✓ | ✓ | ✓ | ✓ |
| IR_HVAC           | - | - | - | - | - | ✓ | - |
| IR_RECEIVE        | - | - | - | ✓ | ✓ | ✓ | ✓ |
| WS2812            | - | - | ✓ | ✓ | ✓ | ✓ | ✓ |
| WS2812_DMA        | - | - | - | - | - | - | - |
| ARILUX_RF         | - | - | - | ✓ | ✓ | ✓ | - |
| SR04              | - | - | - | ✓ | ✓ | ✓ | ✓ |
| TM1638            | - | - | - | - | - | ✓ | - |
|**Feature or Sensor**     | **minimal** | **basic** | **classic** | **sonoff** | **knx**  | **sensors** | **display**
| HX711             | - | - | - | ✓ | ✓ | ✓ | ✓ |
| RF_FLASH          | - | - | - | ✓ | ✓ | ✓ | - |
| TX20_WIND_SENSOR  | - | - | - | ✓ | ✓ | ✓ | ✓ |
| RC_SWITCH         | - | - | - | - | - | ✓ | - |
| RF_SENSOR         | - | - | - | - | - | ✓ | - |
| SM16716           | - | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| DISPLAY           | - | - | - | - | - | - | ✓ |
| DISPLAY_LCD       | - | - | - | - | - | - | ✓ |
| DISPLAY_SSD1306   | - | - | - | - | - | - | ✓ |
| DISPLAY_MATRIX    | - | - | - | - | - | - | ✓ |
| DISPLAY_ILI9341   | - | - | - | - | - | - | ✓ |
| DISPLAY_EPAPER_29 | - | - | - | - | - | - | ✓ | 