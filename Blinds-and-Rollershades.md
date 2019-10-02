This driver supports up to four shutters on the ESP82xx with and without input switches (e.g., wall switches to manually override) with normal power ON/OFF motors and with momentary pulse motors. With four shutters at least 8 relays are needed. A GPIO expander such as an PCF8475 can be used for this purpose.

Enable shutter support with `SetOption80 1`. 

This driver assumes that the first relay opens the shutter and the second relay closes the shutter. You can define which relay is the first relay as long it is and odd numbered relay (e.g., 1,3,5,7,...).

The device must have at least two relays (e.g., a Sonoff Dual R2). Otherwise this feature won't work.

There are three different shutters modes:
1. Normal Operation (`ShutterMode` = `0`)
   - `Relay1` OFF/DOWN, `Relay2` OFF/UP
   - `PulseTime 0`
   - Interlocked relay pair (e.g., `Interlock 1,2`)
   - `Interlock ON`
2. Short Circuit Safe (`ShutterMode` = `1`)
   - `Relay1` OFF/DOWN, `Relay2` OFF/UP
   - `PulseTime 0`
3. Pulsemotors (`ShutterMode` = `2`)
   - `Relay1` OFF/DOWN PULSE, `Relay2` OFF/UP PULSE
   - `PulseTime1 2`, `PulseTime2 2`
   - Interlocked relay pair (e.g., `Interlock 1,2`)
   - `Interlock ON`

Diagrams for Normal, Stepper motor, and Short Circuit-Safe configurations are available at the end of this page. Even if you do not have two motors, you will have to connect 3 wires.

**After setting the options for shutter mode, you have to reboot the device.** Otherwise, the sliders won't be available in the web UI, and the `ShutterOpenDuration`and  `ShutterCloseDuration` commands will report "Shutter unknown". Send `ShutterRelay<x> 1` and check what `ShutterMode` is displayed:
```
Shutter accuracy digits: 1
Shutter 0 (Relay:1): Init. Pos: 20000 [100 %], Open Vel.: 100 Close Vel.: 100 , Max Way: 20000, Opentime 10.0 [s], Closetime 10.0 [s], CoedffCalc: c0: 0, c1 200, c2: 200, c3: 0, c4: 0, binmask 3, is inverted 1, ShutterMode 0
```

You will see a new slider in the web UI to control the first shutter. Normally `ShutterPosition 0` is fully closed and `ShutterPosition 100` is fully open. If you need this reversed (required if you use it with KNX), you can invert the definition with the `ShutterInvert 1` command.

![ShutterWeb1](https://user-images.githubusercontent.com/34340210/65997878-3517e180-e468-11e9-950e-bfe299771233.png)

There is a [new video](https://www.youtube.com/watch?v=Z-grrvnu2bU) that shows how to calibrate a shutter.  

## Preparation:
* `ShutterOpenDuration` `1..255` *(default = `10`)* - time, in seconds, to fully open the shutter. e.g., `ShutterOpenDuration 45`  
* `ShutterCloseDuration` `1..255` *(default = `10`)* - time, in seconds, to fully close the shutter. e.g., `ShutterCloseDuration 30`  
* If your shutter reacts on pulses instead of duration, define `PulseTime<x> 2` on both relays. The behavior will change to a momentary switch that needs pulses to start and stop.  
* Set the 50% open position of the shutter. Move the shutter manually to the actual 50% position and write down the result from `ShutterPosition<x>` (e.g., 63). Then close the shutter completely and use `Shutter50Percent 63`. Restart the device for the setting to take effect.
* `ShutterRelay` - define the first relay to use for your shutter *(default = `1`)*. e.g., `ShutterRelay 3` to use Relay3 and Relay4
* Ensure that the switch on the first relay Opens the blinds
* Ensure that the switch on the second relay Closes the blinds

## Operation
The following commands are supported:
- ShutterOpen
- ShutterClose
- ShutterStop
- ShutterPosition (`0..100`) `0` = Close, `100` = Open (if inverted: `100` = Close, `0` = Open)

## Rules
Tasmota rule triggers:  
- `Shutter<x>#Position`
- `Shutter#Moving` is triggered every second if the shutter is moving
- `Shutter#Moved` is triggered ONCE after the shutter stopped
You can also use the shutter direction or ShutterPosition to trigger an rule.  

If you have more than one shutter it is not possible to know which shutter is moving.

Examples:  
- `Rule1 ON Shutter1#Position DO Publish hm/status/sonoff/level {"%value%"} ENDON`

- You can also open/close or set a specific position for the shutter. This example drives the second shutter to the same position as the first shutter:  
  `Rule2 ON Shutter1#Position DO ShutterPosition2 %value%" ENDON`

## Calibration
Commands available:  
- ShutterOpenDuration
- ShutterCloseDuration
- ShutterRelay
- Shutter50Percent
- ShutterSetClose
- ShutterInvert
- ShutterCalibration

Set the ShutterOpenDuration to the time the shutter needs to open completely. You can also use a fraction of seconds if you enter the number with a decimal point, e.g. 45.7 . Set the ShutterCloseDuration at least to the time the shutter needs to close completely. If your shutter does not close completely or run too long on close you can define the Calibration point of a closed shutter with ShutterSetClose. Move the shutter to the close point and execute ShutterSetClose command: the ShutterPosition will be reset to 0 (ShutterClose).

## Support for stepper motors
There are shutters that have two relays but only need a pulse to start or stop. Depending on the current situation a pulse will stop the shutter or send it into a specific direction. To use these kinds of shutters you have to define two pulse timers on each relay. The minimum setting that seems to make it work consistently is `2`. A `PulseTime` setting of `1` does not work. If your shutter moves too fast an does not react to a stop command, increase the setting to `3` or `4`. 

## Support non-linear movements
Some shutters need some time from totally closed until they begin in moving with the bottom-most part and opening the window. This often results that 50% open is only 30% or less. You can correct this by the calibration command Shutter50Percent to the value of 50% real opening. e.g. 63. setting the value to 0 or 50 resets the calibration. From 5% opening to 100% opening now the value should correlate to the physical opening. ShutterPosition 1-5 is doing the "rest".
Process:
* ShutterClose (check, if completely closed)
* Shutter50Percent 50 (reset to default)
* move automatic or manually to real 50% opening. ShutterPosition and write down actual value e.g. 63
* ShutterClose
* Shutter50Percent 63
* Restart 1

## More support for non-linear movements:
If you really rely on the %-opening being the same like you do in the interface with ShutterPosition there is a granular calibration matrix available. Ensure before that ShutterClose and ShutterOpen hit more or less exactly the end positions. Ensure all calibration is to default:
* Shutter50Percent 50
* ShutterCalibration 30 50 70 90 100
* Restart 1
* ShutterClose
Now move the shutter to the following positions (30 50 70 90 100) and measure in cm the opening. Please see the following example. 
* ShutterPosition 30
* ShutterPosition 50
* ShutterPosition 70
* ShutterPosition 90
* ShutterPosition 100

now put in your measurements as calibration:
ShutterCalibration 15 50 100 150 180


## Tested stress situation
* you can change the ShutterPosition at any time. The shutter will stop and revert or update to the new position like you would expect. Also, open and close can be sent at any time
* actual position will be saved AFTER movement is ready and save for reboot. Restart during movement will lose the current position
* switching off/on the relay directly works. In momentary mode, the switches stop or start the motor. The firmware takes care of the direction and proper update of the position
* You can define SWITCH1 and SWITCH2 or BUTTON1 and BUTTON2 to manually control the shutter. Please be aware that it might require to set SWITCHMODE1 4 and SWITCHMODE2 4 (inverse follow) to get a proper behavior.

## Special configuration for SONOFF DUAL R2 required
If you are using a Sonoff Dual R2, you must use the following Template:  
`{"NAME":"Sonoff Dual R2","GPIO":[17,255,0,255,0,22,18,0,21,56,0,0,0,0],"FLAG":0,"BASE":39}`


## Home Assistant support
It looks like the following configuration makes the shutter completely work in Home Assistant. Please take this as an example. You need to change topics and templates to your configuration. Note that this example are outdated from HA 0.82 version:
```yaml
cover:
 - platform: template
   covers:
     tapparella_studio:
       friendly_name: "Tapparella Studio"
       position_template: "{{ states.sensor.posizione_tapparella_studio.state | int }}"
       open_cover:
         service: mqtt.publish
         data:
           topic: 'cmnd/tapparellaStudio/shutteropen'
       close_cover:
         service: mqtt.publish
         data:
           topic: 'cmnd/tapparellaStudio/shutterclose'
       stop_cover:
         service: mqtt.publish
         data:
           topic: 'cmnd/tapparellaStudio/shutterstop'
       set_cover_position:
         service: mqtt.publish
         data_template:
           topic: 'cmnd/tapparellaStudio/ShutterPosition'
           payload: '{{position}}'
```

Here another example of onother user integrated into home-assistant in a different way:

```yaml
cover:
  - platform: mqtt
    name: "Test"
    availability_topic: "hm/tele/sonoff_cover/LWT"
    state_topic: "hm/stat/sonoff_cover/RESULT"
    command_topic: "hm/cmnd/sonoff_cover/backlog"
    value_template: '{{value_json.ShutterPosition1}}'
    qos: 1
    retain: true
    payload_open: "ShutterOpen"
    payload_close: "ShutterClose"
    payload_stop: "ShutterStop"
    state_open: "ON"
    state_closed: "OFF"
    payload_available: "Online"
    payload_not_available: "Offline"
    optimistic: true
    tilt_command_topic: 'hm/cmnd/sonoff_cover/ShutterPosition'
    tilt_status_topic: 'hm/cmnd/sonoff_cover/ShutterPosition'
    set_position_topic: 'hm/cmnd/sonoff_cover/ShutterPosition'
    tilt_min: 0
    tilt_max: 100
    tilt_closed_value: 0
    tilt_opened_value: 100
```

Starting from Home-assistant ver. 0.82.0, the configuration requirements have changed. Below you can find example of new configuration for roller shutter with position option. It assumes that you have configured the value `%prefix%/%topic%/` in the Full Topic MQTT parameter.  Replace `sonoff` with your configured topic:  
```yaml
cover:
  - platform: mqtt
    name: "Balcony Blinds"
    availability_topic: "tele/sonoff/LWT"
    payload_available: "Online"
    payload_not_available: "Offline"
    position_topic: stat/sonoff/Shutter1
    position_open: 100
    position_closed: 0
    set_position_topic: "cmnd/sonoff/ShutterPosition"
    command_topic: "cmnd/sonoff/backlog"
    payload_open: "ShutterOpen"
    payload_close: "ShutterClose"
    payload_stop: "ShutterStop"
    retain: false
    optimistic: false
    qos: 1
```
You can check [Issues post 130](https://github.com/stefanbode/Sonoff-Tasmota/issues/130) about this configuration.

To make Home-Assistant keep persistence of shutter position through reboots, execute following command in Tasmota console:

`PowerRetain 1`

## Adding more than ONE shutter
All commands support an INDEX after the command like ShutterPosition3 45 to open shutter 3 to 45%. By default, ONLY shutter 1 is enabled. To enable the second shutter you must send the command ShutterRelay2 3 or whatever your relays is for that shutter. As long as it is not 0, it will now show up and let you define all the other values, too. Shutters must be enabled ONE after another (1,2,3,4). You cannot disable the shutter in the middle. e.g. ShutterRelay2 0. In this case the software prevents the mess and go back to just ONE shutter, even if ShutterRelay3 and 4 is defined.

![ShutterWeb4](https://user-images.githubusercontent.com/34340210/65997879-3517e180-e468-11e9-9c44-9ad4a4a970cc.png)

Normal wire configuration with a PCF as digital IO (example):
![Normal wire](https://user-images.githubusercontent.com/34340210/65997880-35b07800-e468-11e9-82d3-8dcaab14b3bf.png)

Short Circuit safe wire configuration  with a PCF as digital IO (example):
![ShortCicuitSafe](https://user-images.githubusercontent.com/34340210/65997877-3517e180-e468-11e9-9b8c-2f0787f977f6.png)

A typical log output (log level `3`) when starting from shutteropen. The first command is `shutterclose`. After closing, open it to 50% with `ShutterPosition 50`  
```
SHT: Accuracy digits: 1
SHT: Shutter 0 (Relay:1): Init. Pos: 20000 [100 %], Open Vel.: 100 Close Vel.: 100 , Max Way: 20000, Opentime 10.0 [s], Closetime 10.0 [s], CoedffCalc: c0: 0, c1 200, c2: 200, c3: 0, c4: 0, binmask 3, is inverted 0, ShutterMode 0
....
CMD: ShutterClose
SRC: Serial
SHT: Position in: payload 0, index 1, source 7
SHT: lastsource 7:, realpos 20000, target 0, payload 0
SHT: Start shutter in direction -1
SRC: Shutter
MQT: stat/<topic>/RESULT = {"POWER2":"ON"}
MQT: stat/<topic>/POWER2 = ON
MQT: stat/<topic>/RESULT = {"ShutterClose1":0}
SHT: Shutter 0: Real Pos: 19000, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 0.5  [s]
CFG: Saved to flash at F5, Count 725, Bytes 4096
SHT: Shutter 0: Real Pos: 17000, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 1.5  [s]
SHT: Shutter 0: Real Pos: 15000, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 2.5  [s]
SHT: Shutter 0: Real Pos: 13000, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 3.5  [s]
SHT: Shutter 0: Real Pos: 11000, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 4.5  [s]
SHT: Shutter 0: Real Pos: 9000, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 5.5  [s]
SHT: Shutter 0: Real Pos: 7000, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 6.5  [s]
SHT: Shutter 0: Real Pos: 5000, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 7.5  [s]
SHT: Shutter 0: Real Pos: 3000, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 8.5  [s]
SHT: Shutter 0: Real Pos: 1000, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 9.5  [s]
SHT: Shutter 0: Real Pos. 0, Stoppos: 0, relay: 1, direction -1, pulsetimer: 0, rtcshutter: 10.1 [s], operationtime 0
MQT: stat/<topic>/SHUTTER1 = 0
SRC: Shutter
MQT: stat/<topic>/RESULT = {"POWER2":"OFF"}
MQT: stat/<topic>/POWER2 = OFF
MQT: tele/<topic>/RESULT = {"Shutter1":{"Position":0,"direction":0}}
CFG: Saved to flash at F4, Count 726, Bytes 4096
....
CMD: ShutterPosition 50
SRC: Serial
SHT: Position in: payload 50, index 1, source 23
SHT: lastsource 23:, realpos 0, target 10000, payload 50
SHT: Start shutter in direction 1
SRC: Shutter
MQT: stat/<topic>/RESULT = {"POWER1":"ON"}
MQT: stat/<topic>/POWER1 = ON
MQT: stat/<topic>/RESULT = {"ShutterPosition1":50}
SHT: Shutter 0: Real Pos: 1500, Target 10000, source: Shutter, start-pos: 0 %, direction: 1, rtcshutter: 0.8  [s]
CFG: Saved to flash at FB, Count 727, Bytes 4096
SHT: Shutter 0: Real Pos: 3500, Target 10000, source: Shutter, start-pos: 0 %, direction: 1, rtcshutter: 1.8  [s]
SHT: Shutter 0: Real Pos: 5500, Target 10000, source: Shutter, start-pos: 0 %, direction: 1, rtcshutter: 2.7  [s]
SHT: Shutter 0: Real Pos: 7500, Target 10000, source: Shutter, start-pos: 0 %, direction: 1, rtcshutter: 3.7  [s]
SHT: Shutter 0: Real Pos: 9500, Target 10000, source: Shutter, start-pos: 0 %, direction: 1, rtcshutter: 4.7  [s]
SHT: Shutter 0: Real Pos. 10000, Stoppos: 50, relay: 0, direction 1, pulsetimer: 0, rtcshutter: 5.0 [s], operationtime 2
MQT: stat/<topic>/SHUTTER1 = 50
SRC: Shutter
MQT: stat/<topic>/RESULT = {"POWER1":"OFF"}
MQT: stat/<topic>/POWER1 = OFF
MQT: tele/<topic>/RESULT = {"Shutter1":{"Position":50,"direction":0}}
CFG: Saved to flash at FA, Count 728, Bytes 4096
```
