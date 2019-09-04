
* Itead Product Page: http://sonoff.itead.cc/en/products/residential/sonoff-touch
* Itead Shop: https://www.itead.cc/sonoff-touch.html
* Itead Wiki: (na)

Other than most Sonoff modules (ESP8266) the Sonoff Touch is based on the ESP8285. Though the actual chip inside may be a [PSF-A85](https://www.itead.cc/wiki/PSF-A85).

## Serial Connection

Please see the [Hardware Preparation](https://github.com/arendst/Sonoff-Tasmota/wiki/Hardware-Preparation) page for general instructions.

As always, you need to access the serial interface. Carefully remove the top PCB from the assembly. The hidden underside of the PCB contains the ESP8285 as shown in the pictures. The **four serial pins** (3V3, Rx, Tx, GND) can be seen in the pictures for the US version (left) and the EU version (right) of the module PCB.

<img title="Sonoff Touch US version" src="https://github.com/arendst/arendst.github.io/blob/master/media/touchus.jpg" width="44%" /> 
<img title="Sonoff Touch EU version" src="https://github.com/arendst/arendst.github.io/blob/master/media/toucheu.jpg" width="48%" align="right" />

Be careful while removing and reassembling the top PCB. The touch sensor should be back in its intended place, be sure to not touch it directly during the modifications.

The Sonoff Touch button is not connected to **GPIO0** and can hence not be used to bring the module into [Programming Mode](https://github.com/arendst/Sonoff-Tasmota/wiki/Hardware-Preparation#bringing-the-module-in-flash-mode). A connection between GPIO0 and GND needs to be made manually. GPIO0 can be found on the right side of the ESP8285 and is the second pin from the bottom, as can be seen on the pictures.

**Note:** Even if you have the PSF-A85 chip inside instead of a default ESP-8285, the GPIO0 pin is in the same location. Pay attention to the corner of the chip with three unused solder contacts. That is where the external antenna connector is located in the images above. The PSF-A85 in the Sonoff Touch does not have the external antenna connector soldered on.

### Arduino IDE Modifications

As the Sonoff Touch is based on the ESP8285 using Flash Mode DOUT you will have to make some changes to the [proposed](https://github.com/arendst/Sonoff-Tasmota/wiki/Prerequisite) Arduino IDE settings as follows:

- Tools → Board → Generic ESP8285 Module
- Flash Size: 1M (64K SPIFFS) - version 4.x.x and before 
- Flash Size: 1M (no SPIFFS) - version 5.x.x and following

### PlatformIO

Appropriate settings are available in the PlatformIO configuration file provided with this firmware.
Even though the settings _seem_ to refer to the wrong chip, the upload script will detect the chip type and flash it in an appropriate manner, see [below](#Flashing_the_ESP-8285)

### Control ON/OFF Leds on Sonoff Touch solution
Soldering the switch LED where the Wifi LED is and than you can control the LED.
When you use the command Ledpower ON.
The Switch LED ist on all the time, even when the switch is off
So you can easy see and find the switch in the dark

![](https://user-images.githubusercontent.com/47263019/52157768-158aa800-2692-11e9-8266-6775fec80c11.jpg)

Or you can soldering the switch LED on 3.3v and ground
but then you cant control the LED, it is always on and very bright

![](https://user-images.githubusercontent.com/47263019/52159715-7d4bed80-26a8-11e9-8ed5-8a21dda1e349.jpeg)
![](https://user-images.githubusercontent.com/47263019/52159716-8046de00-26a8-11e9-83fc-7334679b620a.jpeg)

hope that helps