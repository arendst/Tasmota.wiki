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
5. Once you get to Tasmota configuration you need to use `Tuya Dimmer` module and GPIO configuration below depending on your hardware. You already know pin connections to MCU.

GPIO | Component
-|-
01 | Tuya Rx (108)
03 | Tuya Tx (107)
&nbsp;|&nbsp;
13 | Tuya Rx (108)
15 | Tuya Tx (107)

6. If device is connecting fine to your router, now is the time to assemble it and connect to a test bulb (or to the final place if you don't mind testing there)

7. Once this is saved and device is rebooted. Open the Tasmota configuration page and you should be able to use Toggle button to toggle dimmer or atleast one of the gangs in a multi gang switch.

8. Follow the process below depending on switch or dimmer.

### Function IDs

As mentioned earlier, the hardware is controlled by MCU and TYWE3S sends commands to MCU over serial to control the hardware. Each hardware function has a function ID which can be different for different models even for same manufacturer. We need to identify the function ids for each of the functions.

To do that, 

1. You need to go to `Configure` -> `Console` option in Tasmota web interface.
2. Type command `weblog 4` to enable verbose logging in web interface.
3. Observe that after every 9-10 seconds you will see things like

```
16:44:47 TYA: Heartbeat
16:44:49 TYA: RX Packet: "55aa0107000501010001000f"
16:44:49 TYA: RX Device-1 --> MCU State: Off Current State:Off
16:44:49 TYA: RX Packet: "55aa01070005020100010010"
16:44:49 TYA: RX Device-2 --> MCU State: Off Current State:Off
16:44:49 TYA: RX Packet: "55aa01070005030100010011"
16:44:49 TYA: RX Device-3 --> MCU State: Off Current State:Off
16:44:49 TYA: RX Packet: "55aa01070005040100010012"
16:44:49 TYA: RX Device-4 --> MCU State: Off Current State:Off
16:44:49 TYA: RX Packet: "55aa0107000807020004000000001c"
16:44:49 TYA: RX Unknown ID=7
16:44:49 TYA: RX Packet: "55aa0107000808020004000000001d"
16:44:49 TYA: RX Unknown ID=8
16:44:49 TYA: RX Packet: "55aa0107000809020004000000001e"
16:44:49 TYA: RX Unknown ID=9
16:44:49 TYA: RX Packet: "55aa010700080a020004000000001f"
16:44:49 TYA: RX Unknown ID=10
16:44:49 TYA: RX Packet: "55aa0107000865020004000000007a"
16:44:49 TYA: RX Unknown ID=101
16:44:49 TYA: RX Packet: "55aa0107000866020004000000007b"
16:44:49 TYA: Rx Unknown ID=102
16:44:49 TYA: RX Packet: "55aa0107000867020004000000007c"
16:44:49 TYA: Rx Unknown ID=103
16:44:49 TYA: RX Packet: "55aa0107000868020004000009870d"
16:44:49 TYA: Rx Unknown ID=104
```

4. The function ids are printed as `TYA: Rx Unknown ID=XXX` We will use these XXX ids in guide ahead


### Dimmer

We need to configure 3 functions of dimmer

1. Dimming Function ID
2. Dimming Range
3. Power metering if supported.
4. Dimming less than 10%

#### Dimming Function ID

Dimming function ID is controlled by [SetOption34](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#Setoption34)
Generally this is `2` or `3`. The easiest is to try both

1. Goto console and type `SetOption34 2`
2. enter command `dimmer 10` and `dimmer 100`

If your bulb responds to `dimmer` commands you have successfully configured dimmer function id. Note it for future. 
If not try id `3` and if even `3` doesn't work keep trying ids from all unknown ids from log till one works.


#### Dimming Range

Once you have figured out the dimming function id, we need to find the maximum dimming range. Once dimming id is set, the logs will keep showing like

```
16:50:55 TYA: Heartbeat
16:50:55 TYA: RX Packet: "55aa03070005010100010011"
16:50:55 TYA: RX Device-1 --> MCU State: Off Current State:Off
16:50:55 TYA: RX Packet: "55aa03070008020200040000000720"
16:50:55 TYA: RX Dim State=7
```

Now using the hardware buttons increase the dimmer to its maximum and observe the log. The `Dim State=XXX` shows the current dimmer level reported by MCU. Once the dimmer is at max, use this number. Now we need to tell Tasmota to use this as maximum. This controlled by [SetOption43](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#Setoption43)
We can set it using `SetOption43 XXX` where XXX is the maximum dimmer state reported in logs.

Once set try `dimmer 100` in the logs and check if the brightness of bulb is same is maximum set using hardware buttons.


#### Power metering

Some Tuya serial devices support Power measurement support over serial. For this its better to use a bulb with known rating. 

Observe in console, the logs would show like

```16:51:13 TYA: RX Packet: "55aa03070005010100010011"
16:51:13 TYA: RX Device-1 --> MCU State: Off Current State:Off
16:51:13 TYA: RX Packet: "55aa03070008020200040000000720"
16:51:13 TYA: RX Dim State=7
16:51:13 TYA: RX Packet: "55aa0307000803020004000000001a"
16:51:13 TYA: RX Unknown ID=3
16:51:13 TYA: RX Packet: "55aa0307000804020004000000251b"
16:51:13 TYA: RX Unknown ID=4
16:51:13 TYA: RX Packet: "55aa0307000805020004000000591c"
16:51:13 TYA: RX Unknown ID=5
16:51:13 TYA: RX Packet: "55aa03070008060200040000098fb5"
16:51:13 TYA: RX Unknown ID=6
```

In here we are interested in the 3 digits before last 2 digits for example
`98f` in `"55aa03070008060200040000098fb5"`

1. Make sure the bulb if off at the moment.
2. Find out the voltage standard of your country (generally 220, 240, 110v) from [table here](https://www.worldstandards.eu/electricity/plug-voltage-by-country/) For example we have 240
3. Multiply that number by 10 (2400) and Convert that number (2400) to Hex using any [hex convertor](https://www.binaryhexconverter.com/decimal-to-hex-converter) which gives you 0x960. 
4. Now see the number nearest to `960` in the logs. In our case it is `98f`. So we expect thats the voltage which is `ID=6` in our example.
5. Set voltage id using [SetOption44](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#Setoption44) by entering command `SetOption44 6`

6. Now set dimmer to 100% by command `dimmer 100` and observe logs.
7. Now we need the power rating of your bulb example `9W`. Multiply by 10 (90) and convert to hex which gives us `5A`. Check which unknown ID is close to `5A` in our case is `59` for `ID=5`. This is the id of `Active Power` function.
8. Set the active power id using [SetOption46](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#Setoption46) using command `SetOption46 5`

9. Once Power and Voltage are set the logs will start showing 

```
16:51:13 TYA: RX Packet: "55aa03070005010100010011"
16:51:13 TYA: RX Device-1 --> MCU State: Off Current State:Off
16:51:13 TYA: RX Packet: "55aa03070008020200040000000720"
16:51:13 TYA: RX Dim State=7
16:51:13 TYA: RX Packet: "55aa0307000803020004000000001a"
16:51:13 TYA: RX Unknown ID=3
16:51:13 TYA: RX Packet: "55aa0307000804020004000000251b"
16:51:13 TYA: RX Unknown ID=4
16:51:13 TYA: RX Packet: "55aa0307000805020004000000591c"
16:51:13 TYA: Rx ID=5 Active_Power=9
16:51:13 TYA: RX Packet: "55aa03070008060200040000098fb5"
16:51:13 TYA: Rx ID=6 Voltage=244.7
```

10. To get current Id, Calculate `Current = Power / Voltage ( 9 / 244.7 ) = 0.0367`. `Multiply this by 1000 = 36.77.`
Now convert `36` to hex which is `0x24`. This is closest to `25` which is our current id 4. 

11. Set the current id using [SetOption45](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#Setoption45) using command `SetOption45 4`.

12. Observe the logs should start showing

```
16:51:13 TYA: RX Packet: "55aa03070008020200040000000720"
16:51:13 TYA: RX Dim State=24
16:51:13 TYA: RX Packet: "55aa0307000803020004000000001a"
16:51:13 TYA: RX Unknown ID=3
16:51:13 TYA: RX Packet: "55aa0307000804020004000000251b"
16:51:13 TYA: Rx ID=4 Current=0.036
16:51:13 TYA: RX Packet: "55aa0307000805020004000000591c"
16:51:13 TYA: Rx ID=5 Active_Power=9
16:51:13 TYA: RX Packet: "55aa03070008060200040000098fb5"
16:51:13 TYA: Rx ID=6 Voltage=244.7
```

13. Power and current should change on dimming high / low. Tasmota web gui should show power values now.

#### Dimming less than 10%

By default tasmota blocks dimming less than 10% for dimmers. Some dimmers can handle less than 10% very well.

1. Turn the dimmer to lowest using hardware button.
2. Check the `Dim state=` in logs to see whats minimum.
3. If `Dim state` is less than 10% of maximum range that was set you need to unset [SetOption69](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#Setoption69) by `SetOption69 0` command.

### Switches

For switches we need to

1. Disable dimming control.
2. Configure the number of relays
3. Configure Power metering.

#### Disable dimming control

By default Tuya dimmer module expects device to be a dimmer so to let Tasmota know that device is a MCU based switch we need to disable dimming controls using [SetOption65](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#Setoption65) by using command `SetOption65 1`

#### Configure number of relays

By default Tuya Dimmer module expects 1 gang switch. There is no way currently to detect the number of relays present in MCU based switch, we need to tell it to Tasmota using [SetOption41](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#Setoption41).
So for 4 gang switch we need to set `SetOption41 3` to tell that we have 3 more 

#### Configure power metering

Power metering configuration is same as for dimmers. Check the power metering section for dimmers.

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

Product Links:

- [AIGLEN](https://www.aliexpress.com/item/WiFi-LED-Dimmer-Switch-220V-110V-Dimming-Panel-Switch-Connected-To-Alexa-Google-Home-Voice-Control/32859257784.html)
- [ALLOMN](https://www.amazon.de/Lichtschalter-Fernbedienung-Timing-Funktion-%C3%9Cberlastschutz-Neutralleitung/dp/B07BKY1N9S)
- [MakeGood](https://www.aliexpress.com/item/32663017309.html?spm=a2g0o.productlist.0.0.2cb63c95dOaB98&algo_pvid=0b6ae362-b37d-43dc-8aa2-2f26263b8d20&algo_expid=0b6ae362-b37d-43dc-8aa2-2f26263b8d20-21&btsid=bfb628ab-6c5b-4236-94f4-b57775d95fee&ws_ab_test=searchweb0_0,searchweb201602_6,searchweb201603_55)