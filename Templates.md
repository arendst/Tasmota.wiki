Starting with Tasmota version **6.5**, devices can be configured by users using a **Template**.

These are intended to be an easy way for users to create and share configurations for devices that are unsupported in Tasmota but have common characteristics with existing modules. We encourage everyone who creates a template for a [new unknown device](Configuration-Procedure-for-New-Devices) to [add it to the database](https://blakadder.github.io/templates/) with an image of the device, links to the manufacturer or where it can be found and, of course, the template for it.

To provide easy processing by Tasmota, a user template is written as a JSON text and could look like this:
```
{"NAME":"UserModule1","GPIO":[17,148,29,149,7,255,255,255,138,255,139,255,255],"FLAG":0,"BASE":18}
```

More about [template properties](Templates#explanation-of-template-properties) at the bottom of the article.

## Template configuration

Go to **Configuration - Configure Template** ...

![How to get to template config](https://i.postimg.cc/8ctGc97L/templat-step0.png)

... and you'll end up looking at this screen.

![Configure Template](https://i.postimg.cc/J03FJbwH/templat-step1.png)

Time to create your template.

### Creating your template <img src="https://i.postimg.cc/3xwMStdc/templat-step2.png" align="right">
1. Change the template name (also defines the name for `Module 0`).
2. Select a module to [**BASE** your template on](Templates#base). If you're not sure, `Module 18` is the best choice. In this example the device is based on Blitzwolf SHP (45) module.
3. Configure the components assigned to the [**GPIOs**](Templates#gpio) to match your device. If you do not know what pins your device uses, employ the [new device configuration procedure](Configuration-Procedure-for-New-Devices) to determine the correct pin assignments.
4. Any GPIO that have no component connected should be set to `None (0)`.  

   > Component `User (255)` is used for GPIO that are to be configurable. In fact, with a Template, every GPIO is easily configurable. So, why ever use `255`? When a Template is declared and activated, it becomes known to the device as `Module 0`. Any GPIO assigned as `255` become GPIO that can be configured through the Module dialog.  
   >
   > Take, for example, a `Sonoff TH`. The design of the device exposes a jack that allows a user to plug in a sensor. The jack on the Sonoff TH is connected to GPIO4. Assigning GPIO4 as `255` allows a Template to be generic for this class of devices. Yet, when a user decides to connect a sensor using the jack, GPIO4 can be configured easily through the Module dialog to be set to the type of sensor connected to the device.

![GPIO configuration](https://i.postimg.cc/44r41GDJ/templat-step3.png)

[Explanation of ADC0](#ADC0)

5. Click on **Save**.

![](https://i.postimg.cc/nVvtCsy0/templat-step4.png)

6. Select `Module 0` in **Configuration - Configure Module**. 

In the example dropdown menu you see the template name that is defined in step 1 (in this case `RGB Smart Plug`) always followed by `(0)`.

![](https://i.postimg.cc/gksFHCkh/templat-step5.png)

After clicking **Save**, your device will reboot with the new settings.

![](https://i.postimg.cc/mgnndBxP/templat-step6.png)

## Exporting your Template

Now that you've set up your previously unsupported device in Tasmota it is time to share the knowledge:

1. Check that `Module 0` is selected in the **Configuration - Configure Module** menu. 
2. Open up **Console** and issue command `Template` which will output a string with the configuration of your currently active template. Our example gives the following:

```
MQT: stat/sonoff/RESULT = {"NAME":"RGB Smart Plug","GPIO":[37,0,39,0,38,134,0,0,131,17,132,21,0],"FLAG":0,"BASE":45}
```

Copy the string `{"NAME":"RGB Smart Plug","GPIO":[37,0,39,0,38,134,0,0,131,17,132,21,0],"FLAG":0,"BASE":45}` and share it on our [device template repository](https://blakadder.github.io/templates/) page.

### Merge Template and module settings

You can set up your device in module **Configuration - Configure Module** and use command `Template 255` to merge the settings from Configure Module with current template into a new Template named "Merged".


## Importing Templates

Go to **Configuration - Configure Other**

![How to get to template config](https://i.postimg.cc/TP4XKFZ0/templat-step1.png)

When there:
1. Paste your template into the Template field
2. Make sure you **check Activate**
3. Click on **Save**. 

![Template configuration](https://i.postimg.cc/sxfCBzTM/templat-step3.png)

The device will reboot with a name reflecting your template name and `Module 0` selected which has your new template stored.

![It is finished](https://i.postimg.cc/8kqMRCRQ/templat-step4.png)
## Template configuration with commands
A user provided template can be stored in Tasmota using the [`Template`](commands#template) command. It has the following parameters.

|Parameter|  Description |
|---------|----------|
` `|Show current Template
`0`|Create template from active module
`1..71`|Create template from a supported module
`{ ... }`|Store template written in a JSON string												

``Template {"NAME":"UserModule1","GPIO":[17,148,29,149,7,255,255,255,138,255,139,255,255],"FLAG":0,"BASE":18}`` stores a complete template based on the Generic module

``Template {"NAME":"AnotherModuleName"}`` updates the name of a stored template

``Template {"FLAG":1}`` updates the flag of a stored template

``Template {"BASE":0}`` updates the base of a stored template to Generic

After setting a template in command line it is necessary to issue `Module 0` command if the device doesn't reboot on its own.

# Explanation of template properties
Let's look again at our example template:

```
{"NAME":"UserModule1","GPIO":[17,148,29,149,7,255,255,255,138,255,139,255,255],"FLAG":0,"BASE":18}
```

The four properties with UPPERCASE property names have the following functionality:

Property name | Property value description
--------------|-----------------------------------------------------------------------------------------------------------
NAME          | Up to 14 characters for the Module name
[GPIO](#gpio) | Up to 13 decimal numbers from 0 to 255 representing GPIO0 to GPIO5, GPIO09, GPIO10 and GPIO12 to GPIO16
[FLAG](#flag) | 8 bit mask flag register
[BASE](#base) | Module number of a hard-coded device to be used when device specific functionality is needed

## GPIO

### GPIO order

```  
GPIO# |00| 01|02| 03|04| 05| 09| 10| 12| 13| 14| 15| 16|  
CODE  [17,148,29,149,52,255,255,255,138,255,139,255,255] 
```

### GPIO functionality
The GPIO functionality numbers are the same as shown by command ``GPIOs``. In addition code 255 is added to select a GPIO as user configurable via the GUI Configure Module menu.

***example***
>In our example the GPIO 00 data element is `17` which corresponds to the `Button1` component, according to the following table. If you change that template element to `9` it would then be assigned as a `Switch1` component instead.

### Components
See [Components](Components) for a complete list

[Google Sheet](https://docs.google.com/spreadsheets/d/10aYCaR3P09omn_vryFGyyq7dS-XK54K2fGAcb4gruik) with the components by number or alphabetically.

## FLAG
The FLAG value is an 8-bit mask where each bit controls a feature. Add FLAG values to set multiple bits.

FLAG | Mask     | Feature description
-----|----------|------------------------------
   0 | xxxxxxxx | No features
<a id="ADC0">	</a>    1 | xxxxxxx1 | Use Analog0 (ADC0) as an input if USE_ADC_VCC, defined in ``my_user_config.h``, is disabled<BR><BR>Selecting ADC0 allows input of an analog signal through the ADC0 (A.K.A. A0) ESP8266 input (pin 6). ADC0 will be reported in telemetry messages as well as in the web UI. It can also be used as a [trigger](Rules#adc0) in [rules](Rules).<BR><BR>**Check your Wi-Fi module**. The [ESP8266 A0 pin](https://arduino-esp8266.readthedocs.io/en/latest/reference.html#analog-input) supports a maximum voltage of 1.0V. Many newer Wi-Fi modules have an on-board voltage divider to support a higher A0 input voltage range (typically in the range between 0 and 3.3 volts). You may need to use a an external voltage divider to ensure your input voltage is in the right range.
   2 | xxxxxx1x | Allow ADC0 as Temperature sensor when define USE_ADC_VCC is disabled.
   4 | xxxxx1xx | Not used
   8 | xxxx1xxx | Not used
  16 | xxx1xxxx | Not used
  32 | xx1xxxxx | Not used
  64 | x1xxxxxx | Not used
 128 | 1xxxxxxx | Not used

## BASE
BASE is the starting module setup for the custom template. Some modules include special programming. If your device is similar to an existing built-in module it is best to use that as a starting point. When you're not sure which BASE module is suitable for your device use the `Generic (18)` module. A list of hard-coded devices can be found in [Modules](Modules).

***example***
>In the [RGB Smart Plug](https://blakadder.github.io/templates/rgbpow.html)
template we used the `BlitzWolf SHP (45)` module as BASE since the power monitoring circuitry is identical but GPIO00 and GPIO02 were changed and an unused GPIO04 was added to enable the RGB LED function. Using that specific module we took advantage of that module's calibrated power monitoring special programming which the `Generic (18)` module does not use.



