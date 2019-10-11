"BME280 sensor, an environmental sensor with temperature, barometric pressure and humidity", [see Datasheet.](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BME280_DS002.pdf)

## Connect BME280 to Sonoff-Basic [based on the GPIO locations](https://github.com/arendst/Sonoff-Tasmota/wiki/Sonoff-Basic#gpio-locations)

* BME280-3.3V -> Sonoff-3.3V
* BME280-GND -> Sonoff-GND
* BME280-SCL -> Sonoff-TX
* BME280-SDA -> Sonoff-RX

![Wirering BME280 with Sonoff BASIC](https://raw.githubusercontent.com/reloxx13/reloxx13.github.io/master/media/tasmota/sonoff-basic-r2/back.jpg)

NOTE:   
YOU NEED TO DISABLE SERIAL LOG COMPLETLY TO ALLOW SENSORS ON TX/RX PINS


On Tasmota web interface go to „Configuration->Configure Module“ and set

![GPIO setting](https://raw.githubusercontent.com/wasi54/MySonoff/master/BME280-Tasmota-GPIO-Setting.png)
