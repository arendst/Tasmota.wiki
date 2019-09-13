There are several Tuya Dimmer and switch variants made by various manufacturers. The dimmers are usually 1 gang that dim mains voltage for various lighting types: incandescent, CFL, and LED. The switches range from 1 to 8 gangs.  
Consult the specific device for the type of bulbs and capacity it supports as well as the bulbs themselves to verify they support dimming.

## Identification and Technical details

The basic identification of a Tuya device is that it is supposed to work with SmartLife App
These switches and dimmers are based on [Tuya TYWE3S Wi-Fi PCB](https://docs.tuya.com/en/hardware/WiFi-module/wifi-e3s-module.html) module along with a MCU. TYWE3S is based on ESP8266 which is supported by Tasmota.

[Wiki page for TYWE3S](https://github.com/arendst/Sonoff-Tasmota/wiki/TYWE3S)

TYWE3S module mostly takes care of Wifi and software features while the MCU controls the actual hardware ( buttons, relays, dimmer, power measurement, etc). MCU is interfaced to TYWE3S using Serial interface which connects to Pins Rx and Tx.

The easiest way to identify if your switch or dimmer uses MCU is by using a continuity tester (multimeter, ohmmeter) and see if any of Rx and Tx pins on TYWE3S connects to any other chip and then check the datasheet of that chip to see if it is a MCU.

## Flashing - Preparation

To boot TYWE3S in flashing mode, GPIO0 needs to be connected to GRND while powering up and can be left grounded for whole process but flashing a TYWE3S connected to a MCU is a bit trickier than one without MCU. This is due the same Rx Tx pins used by MCU and serial programmer for flashing. TYWE3S cannot be booted to flash mode with MCU sending data over the same pins.
To be able to do that, we need to disable MCU from sending data over Rx and Tx pins. There are couple of ways to do it

1. Disconnect TYWE3S module from the rest of board. _(Naah, too much work)_
2. Just break the Rx track from MCU to TYWE3S, flash and then reconnect. _(Messy work, we want cleaner approach)_
3. Just keep MCU disabled while flashing TYWE3S without any soldering / cutting. _(We like that)_

The easiest is to keep MCU disabled by finding the NRST/RST (Reset) pin of MCU from its datasheet and connect it to GRND for whole flashing process. This will keep MCU disabled while you flash TYWE3S.
There are some jumper or test points in switches that connect to MCU, you might be lucky to find one that connects to RST and GRND that you can easily solder on or else you can just find out the voltage on pins next to RST and if any of it is at GRND level, just keep it shorted with test probe before you power everything on till you finish flashing.

1. You can either 3D print a [flashing Jig](https://www.thingiverse.com/thing:3231225) and use pogo pins to make nice and easy to use flashing jig
2. or Solder wires directly onto TYWE3S
3. or If you are not good with soldering like me, you can use a jumper header like the one below and just bend the pins to match VCC, Rx Tx GPIO0 and GRND. You can just press jumper header to the soldered contacts.

![](https://www.mouser.co.uk/images/tycoelectronics/lrg/PR1055044A_header_SPL.jpg)

## Flashing - Process

Once you are done identifying the pins and ready to connect, *BEFORE connecting USB to PC* you need to connect them like

**NOTE : Use 3.3V NOT 5V**

TYWE3S | USB Serial Programmer
-|-
RX | TX
TX | RX
GPIO0 | GRND
GRND | GRND
VCC | 3.3V

(If MCU present)
MCU Pin RST to GRND

I would recommend you using a Tasmota development build atleast version 6.6.0.7. There are lots of Tuya Serial fixes / features added in there and the tutorial below expects them.

Now you need to follow the commands explained in [Tasmota tutorial here](https://github.com/arendst/Sonoff-Tasmota/wiki/Flashing)

TIP: If you are using jumper headers use `sleep 15 &&` before your commands, this would free your hand and give you some time to set the jumper pins and connect the usb to PC.

## Configuration

1. Once Tasmota is flashed on TYWE3S, just disconnect GRND -> GPIO0 connection and power it again from USB. 
2. On your PC, you should see a wifi network name "sonoff-xxxx" where is a number from ESP's mac address.
3. Connect to it and enter the Wifi details for your wifi router and click save.
4. Connect back to your wifi router and now you need to find the IP of newly connected Tasmota. Refer this very [good video from SuperHouseTV](https://www.youtube.com/watch?v=IcOFeIcLFFo&t=1623s) (ignore flashing information) about Tasmota configuration.
5. Once you get to Tasmota configuration you need to use `TuyaMCU` module and GPIO configuration below depending on your hardware. You already know pin connections to MCU.

GPIO | Component
-|-
01 | Tuya Rx (108)
03 | Tuya Tx (107)
&nbsp;|&nbsp;
13 | Tuya Rx (108)
15 | Tuya Tx (107)

6. If device is connecting fine to your router, now is the time to assemble it and connect to a test bulb (or to the final place if you don't mind testing there)

7. Once this is saved and device is rebooted. Open the Tasmota configuration page and you should be able to use Toggle button to toggle dimmer or atleast one of the gangs in a multi gang switch.

8. Follow the process [here](https://github.com/arendst/Sonoff-Tasmota/wiki/TuyaMCU) depending on switch or dimmer.

## Product Specific guides (below)

### Otim Dimmer

![](https://github.com/digiblur/TuyaDimmer-Tasmota/raw/master/IMG_0788.JPG)
![](https://github.com/digiblur/TuyaDimmer-Tasmota/raw/master/IMG_1946.JPG)
![](https://github.com/digiblur/TuyaDimmer-Tasmota/raw/master/IMG_4881.JPG)
![](https://github.com/digiblur/TuyaDimmer-Tasmota/raw/master/IMG_8149.JPG)

[Flashing and Setup Video Guide](https://www.youtube.com/watch?v=fyxxk2NrKG8)

These devices use a Tuya TYWE3S Wi-Fi PCB module.  Once the switch is carefully popped open you will need to remove the ribbon cables for flashing and ease of soldering.  An easy soldering method is to take several Dupont style jumper wires, cut one end off, and apply a bit of solder to each stripped end. This will keep the wire flexible and prevent any circuit board pads from ripping off. Apply a bit of solder to each pad necessary to flash (double check your pin-outs).  Once the wire and pad have solder simply put the two together and apply a bit of heat and they will join together.  

![tywe3s_3](https://user-images.githubusercontent.com/3240875/43324698-669affd6-917a-11e8-8e06-c800741bfb68.png)
![chip_wires](https://user-images.githubusercontent.com/3240875/43324672-578ffcbc-917a-11e8-800c-f1d008ca3cf4.JPG)

Attach the GPIO0 wire to ground during initial boot to flash. You may need to also connect MCU RST to GND during initial boot to get it into programming mode as described [here](https://forum.iobroker.net/topic/9886/tuya-jinvoo-unterputz-wandschalter/17). A 3-pin header bridged together works great with GPIO0, GND and the GND from the USB flasher attached. (TX pin to RX pin and RX pin to TX pin on USB flash adapter). Verify that you are using 3.3volts to flash, **NOT 5V!**

Product Links:

- [Oittm](https://www.amazon.com/gp/product/B07D127YL5)
- [Moes DS01](https://www.amazon.com/gp/product/B07DRG19S6) ([Template](https://blakadder.github.io/templates/moes_DS01.html))
- [Konesky](https://www.amazon.fr/gp/product/B07L3LNVG1/)
- [Heygo](https://www.amazon.com/gp/product/B07JG6T1G8/)

### Costco Charging Essentials

This devices use a Tuya TYWE1S Wi-Fi PCB module. And it uses U1TX (GPIO15) and U1RX (GPIO13) to communicate between ESP8266 and MCU, no other GPIO is used in this device.

#### Flashing

![tywe1s](https://user-images.githubusercontent.com/34905120/47533504-f524a380-d881-11e8-9b23-61c20074b06f.png)
![CE Dimmer](https://user-images.githubusercontent.com/34905120/47618033-a30f9800-daa4-11e8-80b7-de041c57ab36.jpg)

The CE dimmer uses standard Tuya GPIO

[Product Link](https://www.costco.ca/CE-Smart-Home-Wi-Fi-Smart-Dimmer-Light-Switch%2c-2-pack.product.100417574.html)

### Touch (EU and US) - Multiple manufacturers

#### Flashing
![Tuya-Touch](https://user-images.githubusercontent.com/1183624/42902025-7b57aa9a-8acd-11e8-8fed-bda9bff28e70.png)

The procedure is similar to above, additionally NRST must be connected to GND during flashing.

#### Optional configuration (recommended)

[`LedState 0`](Commands#ledstate) Only use the green LED for Wi-Fi/MQTT connectivity status.  

### Zemismart Curtain Motor
Curtain motors come in a confusing array. This one has a little Wi-Fi dongle, that looks like a USB stick. But it talks using `9600 8N1`, not USB. This means we can unplug the Tuya Dongle and flash it without worrying about the PCI micro. Excellent.

![Dongle and Motor](https://user-images.githubusercontent.com/43923557/64846609-25735d00-d661-11e9-8d51-a315c45fc462.jpg)

![TY-TYWE1S PCB](https://user-images.githubusercontent.com/43923557/64846576-18566e00-d661-11e9-8025-c2e400384267.jpg)

`U1RX` and `U1TX`, top right of the module are connected to the USB plug on `D-` and `D+` respectively. This dongle uses a Tuya TYWE1S, which is an ESP8266 with 2MB flash. USB3 pin `R-` connects the onboard LED to the MCU via a 4k7 resistor. `R+`, `T+`, and `T-` are all unused and unconnected on the motor PCB, so I liberated them for soldering to `GPIO0`, `U0RX` and `U0TX`, to flash the chip.

![modded_tuya](https://user-images.githubusercontent.com/43923557/64847157-7899df80-d662-11e9-8133-2c6201658ec2.jpg)

* short GPIO0 and flash Tasmota
* Connect to your Wi-Fi and get MQTT and SSL working
* change to TuyaMCU with `module 54` (will reboot)
* Switch from U0RX/TX to U1RX/TX with `backlog gpio1 0; gpio3 0; gpio15 107; gpio13 108` (will reboot)
* Treat DpId 0x65 as a Dimmer with `tuyamcu 21,101`
* Allow the dimmer to get down to 1% with `setoption69 0`

And done. The curtain motor now presents as a Dimmer, with 100% full brightness = fully closed, and 0% full darkness = fully open. 

The curtain motor also presents DpId 0x66 as a single event "Full Open" `00`, "Full Close" `01`, and "Stop" `02` command; but as of September 2019, I can't see how to get that working.

The curtain motor also presents DpId 0x67 as a Boolean. I have only seen value 0x01 in all my prodding. `55 aa 00 07 00 05 67 01 00 01 01 75` = 07 Status, 0005 length, 67 DpId, 01 type, 0001 length, 01 value, 75 checksum

### Product Links:

- [AIGLEN](https://www.aliexpress.com/item/WiFi-LED-Dimmer-Switch-220V-110V-Dimming-Panel-Switch-Connected-To-Alexa-Google-Home-Voice-Control/32859257784.html)
- [ALLOMN](https://www.amazon.de/Lichtschalter-Fernbedienung-Timing-Funktion-%C3%9Cberlastschutz-Neutralleitung/dp/B07BKY1N9S)
- [MakeGood](https://www.aliexpress.com/item/32663017309.html?spm=a2g0o.productlist.0.0.2cb63c95dOaB98&algo_pvid=0b6ae362-b37d-43dc-8aa2-2f26263b8d20&algo_expid=0b6ae362-b37d-43dc-8aa2-2f26263b8d20-21&btsid=bfb628ab-6c5b-4236-94f4-b57775d95fee&ws_ab_test=searchweb0_0,searchweb201602_6,searchweb201603_55)
- [ZemiSmart](https://www.zemismart.com/zemismart-smart-curtain-alexa-google-home-electric-stage-curtain-motorized-tuya-wifi-curtain-motor-with-track-p0160-p0160.html)