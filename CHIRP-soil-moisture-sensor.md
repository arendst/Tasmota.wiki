Chirp is a plant watering alarm which uses capacitive sensing to measure moisture. It provides ambient and temperature readings. A "sensor mode only" version (without the chirp function) is available and probably the preferred variant for Tasmota.  
See [Catnip electronics](https://www.tindie.com/stores/miceuz/) for further information.

### Connecting to an ESP8266

It uses a standard I2C-connection with 3.3V and GND.

### Tasmota Configuration

The driver is disabled by default. You must remove the forward slashes before you compile to enable it.  
`#define USE_CHIRP `

In the Configuration -> Configure Module page, select the suitable pins:  
  
Example (Wemos Mini D1):  
1. **Module Type : 18 Generic**
2. **D2 GPIO4 : 06 I<sup>2</sup>C SDA**
3. **D1 GPIO5 : 05 I<sup>2</sup>C SCL**

At boot time the driver will scan the I2C bus for CHIRP-sensors and enumerate them starting with 0. The sensor has a default I2C address of 0x20, which can be changed within the driver so that multiple sensors are possible. 

 ### Tasmota commands

**CHIRPSCAN** will re-scan the I2C bus and re-enumerate the sensors.

**CHIRPSELECT** will select the active sensor, which can receive commands. To select the first sensor use `CHIRPSELECT 0`.  

**CHIRPSET**  will set the new I2C address for the selected sensor. Use decimal address.  
 To change active sensor to 0x1f (=31) use `CHIRPSET 31`.  

**CHIRPSLEEP**  will put the selected sensor into sleep mode.

**CHIRPWAKE**  will wake the selected (sleeping) sensor.  

**CHIRPRESET**  will reset the selected sensor.

### Sensor readings

The original explanation from the manufactorer can be found on this [tindie page ](https://www.tindie.com/products/miceuz/i2c-soil-moisture-sensor/).  
It is important to understand, that the light sensor does not provide LUX but a relative reading (0 - 65535), where more light means a lower value!  At the moment we do use ILLUMINANCE with the incorrect unit of LUX in TASMOTA in order to save a bit of memory.  
The driver will sync with the TELEPERIOD and start the measure cycle about 10 seconds before the next TELE message. 

### Known issues

The sensor is relativly slow and therefore the driver will (tries to) slow down the I2C-bus-speed plus extend the CLOCKSTRETCHLIMIT. A long discussion about it can be found [here.](https://github.com/Apollon77/I2CSoilMoistureSensor/issues/8)  
The problem seems to occure mostly when the sensor shall wake up from sleep. That's why the already implemented auto-sleep-wake-function is currently deactivated in the driver. 
Typically when you get readings of 0 for all 3 measurements, then the I2C bus is likely "frozen". The expected result for I2CSCAN on the console is  {"I2CScan":"Error 4 at 0x01"}.  
A restart (RESTART 1) of TASMOTA should be enough, but maybe you need to do a power cycle. 
Different core-SDK's may lead to different behaviour.  









