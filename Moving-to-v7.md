With version 7 of Tasmota all the references to _sonoff_ are replaced with **tasmota**.

First thing that you need to change is the default grouptopic.

Change grouptopic to new one for all old devices with:
```haskell
Publish cmnd/sonoffs/GroupTopic tasmotas
```

Default OTAUrl is now `http://thehackbox.org/tasmota/tasmota.bin` (if you have other builds in your OTAUrl just change sonoff to tasmota)

Change OTAUrl to new one for all devices (after changing grouptopic with the above command):

```haskell
Publish cmnd/tasmotas/OTAUrl http://thehackbox.org/tasmota/tasmota.bin
```

New default theme is Dark, if you want all your devices on the dark side use:
```
WebColor {"WebColor":["#eaeaea","#252525","#4f4f4f","#000000","#dddddd","#65c115","#1f1f1f","#ff5661","#008000","#faffff","#1fa3ec","#0e70a4","#d43535","#931f1f","#47c266","#5aaf6f","#faffff","#999999","#eaeaea"]}
```
