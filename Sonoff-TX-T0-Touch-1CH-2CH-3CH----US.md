June 2019 - Devices delivered with Sonoff v3.3.0 stock firmware.

- [Product page](https://www.itead.cc/sonoff-tx-series-wifi-smart-wall-switches.html)
- [Banggood](https://www.banggood.com/SONOFF-T3-EUUSUK-AC-100-240V-123-Gang-TX-Series-WIFI-Wall-Switch-433Mhz-RF-Smart-Wall-Touch-Light-Switch-For-Smart-Home-Work-With-Alexa-Google-Home-p-1470799.html?rmmds=search&ID=3426528397&cur_warehouse=CN)

Serial flashing works for this device. You may wish to check whether the [Sonoff DIY](Sonoff-DIY) flashing method works if this device is upgraded to v3.3.1.

Board label: `T0US TOUCH v1.0 2008.11.15`

* TX T0 US, 1-3CH boards are physically the same.
* Only need the "top board" to flash (not the bottom relay part) -- don't power with mains (you can't if you only use top anyway)
* R19 is tied to GPIO 0 to enter flash mode, just like on T1 but in a different spot for t0 (or US?).
  - Find the C2 (j1) pins and look directly up about half inch for r19
* Ensure that you select 3.3v and **not 5v!** to flash the board.
* ESP8285 - 1M - DOUT - erase flash - 115200 baud

Like the T1, this does not have enough room to solder a header on.

Use a piece of thick cardboard to lay your top board on. Firmly press some jumpers through the serial holes into the cardboard.

If you push these through at an angle will be good enough to make contact to connect to your serial adaptor, trial and error but is not hard. See photo below.

Regular flashing steps apply: connect Ground, Vcc TX, RX to your serial adaptor. Pay attention to TX/RX!

For flash mode, use another jumper through the ground hole on the C2 pins (left of the serial and label J1). Same as above, push the jumper through cardboard to secure it.

While powered off hold the other end of jumper to R19 and then power up (plug in your USB serial adaptor).

Hold it for 3-5 seconds after it powers up before removing it. 

You should not see the network status led flash anymore, then you know you're in flash mode. If its flashing power off and try again.

Using the TX T1 1-3 device template will work. A new T0 template is forthcoming. 

![image](https://user-images.githubusercontent.com/52976730/61833228-9c4e5f80-ae41-11e9-909b-1ea5d10f9deb.png)
![image](https://user-images.githubusercontent.com/52976730/61833325-f3eccb00-ae41-11e9-896a-4e9ebe4f47d9.png)