
***** DO NOT PERFORM THIS MODIFICATION WITHOUT REMOVING POWER FROM THE PZEM FIRST! *****

PZEM016 Modules can be converted from RS485 to TTL serial level devices by simply removing the internal MAX485 chip and adding two internal jumper wires. This will bring the serial port connections out via the four-pin terminal block. Pin A is now TTL serial out and pin B TTL serial in. The modification retains the optical isolation used by the PZEM for safety to ensure no high voltages on the outputs.

In my case I used a bare 5V ESP8266 dev board and connected it up using four wires to use the 5V power from the PZEM016 module to power the ESP8266. This required an 100uf cap across the 5V line to work reliably.

Note the PZEM TTL output is at 5V levels. Depending on who you believe the ESP8266 may have 5V tolerant inputs. I am not using any level shifters, but I don't care if I burn out an ESP8266 or two. You may want to use a level shifter.  


On the Sonoff-Tasmota you simply need to configure the Pin A to be "PZEM016 Rx (98)" in and Pin B to be "PZEM0XX Tx (62)" 


![PZEM016 Close Up](https://www.dropbox.com/s/h7xc5z49s2076a6/pzem016-01.jpg?dl=0)
![PZEM016 Big Picture](https://www.dropbox.com/s/j26ys5ayob618vy/pzem016-02.jpg?dl=0)
![Completed unit](https://www.dropbox.com/s/atdph2hwng0m4j9/pzem016-03.jpg?dl=0)