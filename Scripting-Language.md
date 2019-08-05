Script Language for Tasmota  - An alternative to Tasmota [Rules](Rules).

[Script Cookbook](Script-Cookbook)

To use, you must compile your own firmware. Add the following compiler directives to `user_config_override.h`:  
```
#ifndef USE_SCRIPT
#define USE_SCRIPT  # adds about 17k flash size, variable ram size
#endif
#ifdef USE_RULES
#undef USE_RULES
#endif  
```

**Optional Features**

These features are enabled by adding the following `#define` compiler directive parameters and then compiling the firmware. These parameters are explained further below in the article.

| Feature | Description |
| -- | -- |
USE_SCRIPT_FATFS CS_PIN | enables SD card support (on spi bus) also enables 4k script buffer  
USE_SCRIPT_FATFS_EXT | enables additional FS commands  
SDCARD_DIR | enables support for WEBUI for SD card directory up and download  
USE_24C256 | enables use of 24C256 i2c eeprom to expand script buffer (defaults to 4k)  
SUPPORT_MQTT_EVENT | enables support for subscribe unsubscribe  
USE_TOUCH_BUTTONS | enable virtual touch button support with touch displays

<BR><BR>To enter a script, go to `Configuration` =\> `Edit script` in the Tasmota web UI menu

The maximum script size is 1535 bytes (uses rule set buffers).  

To save code space almost no error messages are provided. However it is taken care of that at least it should not crash on syntax errors.  


<BR><BR>**Scripter Features**
- Up to 50 variables (45 numeric and 5 strings, maybe changed by #define)  
- Freely definable variable names (all names are intentionally case sensitive)  
- Nested if,then,else up to a level of 8  
- Math operators  `+`,`-`,`*`,`/`,`%`,`&`,`|`,`^`  
- All operators may be used in the op= form  
  e.g., `+=`  
- Left right evaluation with optional brackets  
- All numbers are float  
  e.g., temp=hum\*(100/37.5)+temp-(timer\*hum%10)  
- No spaces are allowed between math operations
- Comparison operators `==`,`!=`,`>`,`>=`,`<`,`<=`  
- `and` , `or` support  
- Hexadecimal numbers with prefix `0x` are supported
- Strings support `+` and `+=` operators  
- String comparison `==`, `!=`  
- String size is 19 characters (default). This can be increased or decreased by the optional parameter on the `>D` section definition
- Comments start with `;`  

**Script Sections**  

>`>D ssize`  
  ssize = optional max stringsize (default=19)  
  define and init variables here, must be the first section, no other code allowed  
  `p:vname` specifies permanent vars (the number of permanent vars is limited by tasmota rules space (50 bytes)
  numeric var=4 bytes, string var=lenght of string+1)  
  `t:vname` specifies countdown timers, if >0 they are decremented in seconds  until zero is reached. see example below  
  `i:vname` specifies auto increment counters if >=0 (in seconds)  
  `m:vname` specifies a median filter variable with 5 entries (for elimination of outliers)  
  `M:vname` specifies a moving average filter variable with 8 entries (for smoothing data)  
  (max 5 filters in total m+M) optional another filter lenght (1..127) can be given after the definition.  
  Filter vars can be accessed also in indexed mode vname[x] (index = 1...N, index 0 returns current array index pointer)  
  Using this filter, vars can be used as arrays  
>
>  Keep variable names as short as possible. The length of all variable names taken together may not exceed 256 characters.  
  Memory is dynamically allocated as a result of the D section.  
  Copying a string to a number or reverse is supported  

>`>B`  
executed on BOOT time  

>`>T`  
executed on teleperiod time (**SENSOR** and **STATE**), get tele vars only in this section  
remark: json variable names (like all others) may not contain math operators like - , you should set setoption64 1 to replace - with underscore

>`>F`  
executed every 100 ms  

>`>S`  
executed every second  

>`>E`  
Executed when a Tasmota MQTT `RESULT` message is received, e.g., on `POWER` change

>`>R`  
executed on restart, p vars are saved automatically after this call  

If a variable does not exist, `???` is displayed for commands  

If a Tasmota `SENSOR` or `STATUS` or `RESULT` message is not generated or a var does not exist the destination variable is NOT updated.  

**Special variables** (read only)  
`upsecs` = seconds since start  
`uptime` = minutes since start  
`time` = minutes since midnight  
`sunrise` = sunrise minutes since midnight  
`sunset` = sunset minutes since midnight  
`tper` = teleperiod (may be set also)  
`tstamp` = timestamp (local date and time)  
`topic` = mqtt topic  
`gtopic` = mqtt group topic  
`prefixn` = prefix n = 1-3  
`pwr[x]` = tasmota power state  (x = 1-N)  
`pc[x]` = tasmota pulse counter value  (x = 1-4)  
`tbut[x]` = touch screen button state  (x = 1-N)  
`sw[x]` = tasmota switch state  (x = 1-N)  
`pin[x]` = gpio pin level (x = 0-16)  
`pn[x]` = pin number for sensor code x, 99 if none  
`pd[x]` = defined sensor for gpio pin nr x none=999  
`gtmp` = global temperature  
`ghum` = global humidity  
`gprs` = global pressure  
`pow(x y)` = calculates the power of x^y  
`med(n x)` = calculates a 5 value median filter of x (2 filters possible n=0,1)  
`int(x)` = gets the integer part of x (like floor)  
`hn(x)` = converts x (0..255) to a hex nibble string  
`st(svar c n)` = stringtoken gets the n th substring of svar separated by c  
`s(x)` = explicit conversion from number x to string  
`mqtts` = state of mqtt disconnected=0, connected>0  
`wifis` = state of wifi disconnected=0, connected>0  

`hours` = hours  
`mins` = mins  
`secs` = seconds  
`day` = day of month  
`wday` = day of week  
`month` = month  
`year` = year  

The following variables are cleared after reading true:  
`chg[var]` = true if a variables value was changed (numeric vars only)  
`upd[var]` = true if a variable was updated  
`boot` = true on BOOT  
`tinit` = true on time init  
`tset` = true on time set  
`mqttc` = true on mqtt connect  
`mqttd` = true on mqtt disconnect  
`wific` = true on wifi connect  
`wifid` = true on wifi disconnect  

**System variables** (for debugging)  
`stack` = stack size  
`heap` = heap size  
`ram` = used ram size  
`slen` = script length  
`micros` = running microseconds  
`millis` = running milliseconds  
`loglvl` = loglevel of script cmds, may be set also  

Remarks:  
If you define a variable with the same name as a special variable that special variable is discarded  

**Tasmota** commands start with `=\>`  
Within commands you can replace text with variables with `%varname%`  
A single percent sign must be given as `%%`  
`->` is equivalent but doesn't send mqtt or any weblog (silent execute, usefull to reduce traffic)

**Special** commands:  
`=\> print` prints to the log for debugging  
    A Tasmota MQTT RESULT message invokes the script's `>E` section. Add `=\> print` statements to debug a script.  
    
- Example:  
  ```
  slider=Dimmer
  power=POWER
  
  if upd[slider]>0
  then
  =>print slider updated %slider%
  endif
  
  if upd[power]>0
  then
  =>print power updated %power%
  endif
  ```

**Conditional Statements**  
There are two syntax alternatives. You may **_NOT_** mix both formats.  
```
if a==b  
and x==y  
or k==i  
then => do this  
else => do that  
endif  
```

OR  

```
if a==b  
and x==y  
or k==i {  
  => do this  
} else {  
  => do that  
}  
```
  
Calculations are permitted in conditional statements, e.g.,  
```
if var1-var2==var3*var4  
then  
```

Remarks:  
The last closing bracket must be on a single line  
The condition may be enclosed in brackets  
and on the same line conditions may be bracketed  e.g. if ((a==b) and ((c==d) or (c==e)) and (s!="x"))  

`break` exits a section or terminates a `for next` loop  
`dpx` sets decimal precision to x (0-9)  
`svars` save permanent vars  
`delay(x)` pauses x milliseconds (should be as short as possible)  
`spin(x b)` set GPIO pin value. `x` (0..16) to value `b` (0,1). Only bit 0 is used. Even values set the pin to zero and uneven values set the pin to 1  
`spinm(x m)` set GPIO pin mode. `x` (0..16) to mode `m` (input=0, output=1, input with pullup=2)  
`ws2812(array)` copies an array (defined with `m:vname`) to the WS2812 LED chain  
The array should be defined as long as the number of pixels. the color is coded as 24 bit RGB  

`#name` names a subroutine, subroutines are called with `=#name`  
`#name(param)` names a subroutines with a parameter is called with `=#name(param)`  
Subroutines end with the next `#` or `>` line or break, may be nested  
Parameters can be numbers or strings and on mismatch are converted  

**For loop** (loop count must not be less than 1)
```
for var from to inc  
next  
```
  
**Switch selector** (numeric or string)
```
switch x  
case a  
case b  
ends  
```
  
**SD Card Support** (+ 10k flash)  
`#define USE_SCRIPT_FATFS` `CARD_CS`  
`CARD_CS` = gpio pin of card chip select   
SD card uses standard hardware spi gpios: mosi,miso,sclk  
A maximum of 4 files may be open at a time  
e.g., allows for logging sensors to a tab delimited file and then download (see example below)  
The download of files may be executed in a kind of "multitasking" when bit 7 of loglvl is set (128+loglevel)  
Without multitasking 150kb/s (all processes are stopped during download), with multitasking 50kb/s (other tasmota processes are running)  
The script itself is also stored on the SD card with a default size of 4096 chars  

Enable SD card directory support (+ 1,2k flash)  
`#define SDCARD_DIR`  
Shows a web SD card directory (submeu of scripter) where you can upload and download files to/from sd card  

`fr=fo("fname" m)` open file fname, mode 0=read, 1=write (returns file reference (0-3) or -1 for error)  
`res=fw("text" fr)` writes text to (the end of) file fr, returns number of bytes written  
`res=fr(svar fr)` reads a string into svar, returns bytes read (string is read until delimiter \t \n \r or eof)  
`fc(fr)` close file  
`ff(fr)` flush file, writes cached data and updates directory  
`fd("fname")` delete file fname  
`flx(fname)` create download link for file (x=1 or 2) fname = file name of file to download  
`fsm` return 1 if filesystem is mounted, (valid sd card found)  

**Extended commands**   (+0,9k flash)  
`#define USE_SCRIPT_FATFS_EXT`  
`fmd("fname")` make directory fname  
`frd("fname")` remove directory fname  
`fx("fname")` check if file fname exists  
`fe("fname")` execute script fname  (max 2048 bytes, script file must start with '>' char on the 1. line)  

**Console script commands**  
`script 1` or `script 0` switch script on or off  
`script >cmdline` executes the script "cmdline"  
Can be used e.g. to set variables  e.g. `script >mintmp=15`  
More then one line may be executed separated by a semicolon e.g. `script >mintmp=15;maxtemp=40`  
The script itself can't be set because the size would not fit the mqtt buffers

**Subscribe, Unsubscribe**  
`#define SUPPORT_MQTT_EVENT`  
`subscribe` and `unsubscribe` commands are supported. In contrast to rules, no event is generated but the event name specifies a variable defined in `>D` section and this variable is automatically set on transmission of the subscribed item