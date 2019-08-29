
**Driver for various meters , heating devices and reed like contacts**

**supports the following signals:**
 
- asci OBIS telegrams emitted from many smart meters and also from P1 meter interface  
- binary SML OBIS telegram emitted from many smart meters  
- binary EBUS telegram emitted by many heaters and heat pumps  (e.g. Vaillant, Wolf)
- binary RAW telegram decodes all kinds of binary data eg EMS heater bus
- counter interface (uses Tasmota counter storage) for e.g. reed contacts either in polling or IRQ mode

there may be more then one software serial driven meter

there are dozens of variants and use cases for this driver and this requires a means of defining these variants

this is done through so called meter descriptors

the recent method which is still available is defining a meter by `#define` pragmas in the compiler  
this requires recompiling the driver after each modification


the new preferred method is using the script editor to define the descriptors in an `>M` section  
for this only one software version is required and a modification can be easily made on the fly. 

the driver falls back to the default #define definition if no `>M` section is found in scripter or scripter is not compiled

**Descriptor defintion**

in script editor define a section called M with the number of different meters wanted (up to 5)
e.g. >M 3

next is defining the type of interface for each meter, seperated by commas

**e.g. +1,3,o,0,9600,OBIS**

- `+1` adds the meter number 1
- the source GPIO pin of signal => here 3 => RX pin
- the type of meter => `o`=obis ASCI type of coding, `s`=sml binary smart message coding, `c`=counter type, `e`=ebus binary coding, `r`=raw binary coding (any binary telegram).
- flag => 0=counter without pullup, 1=with pullup 
- parameter => on `o,s,e,r` type serial baud rate, on type `c` positive value means counter poll interval, negative value irq driven counters with this debounce time (milliseconds)
- MQTT JSON prefix up to 7 chars,this prefix is also shown in WEBUI


the list of meter entries start with the meter number to which this decoder belongs. (up to 16 entries, #define MAX_VARS 16)

**e.g. 1,1-0:1.8.0*255(@1,consumption,KWh,Total_in,4**

- meter number, comma separated
- then until `@` char => sequence to decode OBIS as ASCI, or SML, EBUS, RAW as HEX ASCI
OBIS: asci OBIS code until the `(` char which indicates the start of the meter value
SML: SML binary OBIS as hex until FF indicating start of SML coded value
EBUS,RAW: hex values of EBUS,RAW block to compare  `xx` means ignore value, `ss` = extract this signed byte, `uu` = extract this unsigned byte, `uuuu` = extract this unsigned word, `ssss` = extract this signed word.
decoding a bit as 0,1 is done after the `@` sign with `bx:` x=0...7 extracting the corresponding bit from a byte. e.g. 1,xxxx5017xxuu@b0:1,Solarpumpe,,Solarpump,0 extracts bit zero

- scaling factor (divisor) (may also be negative or smaller then zero e.g. 0.1 => result * 10)
  when decoding a string result (e.g. meter serial) put a # char here (only in one line per meter) after the # char you need a termination char at OBIS a `)`
- name of signal in WEBUI (max 23 chars)
- unit of signal (max 7 chars)
- name of MQTT signal (max 23 chars)
- number of decimals (decimal precision) (if you add 16 here the signal is transmitted immediately else on teleperiod)

`#` char terminates the list


**special cmds**

with the '=' char at the beginning of a line you may do some special decoding  

- `=m` does math  `+,-,*,/` a `#` before a number designates a constant number
example
`=m 3+4+5/#3`  add result of decoder entry 3,4,5 and divided by 3 (average)

- `=d` difference calculated time difference within a decoder entry
example
`=d 3 10`  calculate difference of decoder entry 3 after 10 seconds each.

- `=h` html text (up to 30 chars)
inserts a html line between entries (these lines do not count as decoder entry)


**some examples:**

**SML descriptor for Hager EHZ363**

\>D

\>B
=>sensor95 r

\>M 1
+1,3,s,0,9600,SML

1,77070100010800ff@1000,Total consumption,KWh,Total_in,4  
1,77070100020800ff@1000,Total Feed,KWh,Total_out,4  
1,77070100100700ff@1,Current consumption,W,Power_curr,0  
1,77070100000009ff@#,Meter Nr,,Meter_number,0  
\#  

**OBIS descriptor for Hager EHZ161**

\>D

\>B
=>sensor95 r

\>M 1
+1,3,o,0,9600,OBIS

1,1-0:1.8.1*255(@1,Total consumption,KWh,Total_in,4  
1,1-0:2.8.1*255(@1,Total Feed,KWh,Total_out,4  
1,=d 2 10 @1,Current consumption,W,Power_curr,0  
1,1-0:0.0.0*255(@#),Meter Nr,, Meter_number,0  
\#  


**COMBO descriptor, Water,Gas,SML**

\>D

\>B
=>sensor95 r

\>M 3
+1,1,c,0,10,H20  
+2,4,c,0,50,GAS  
+3,3,s,0,9600,SML  

1,1-0:1.8.0*255(@10000,Water reading,cbm,Count,4  
2,=h==================  
2,1-0:1.8.0*255(@100,Gas reading,cbm,Count,3  
3,77070100010800ff@1000,Total consumption,KWh,Total_in,3  
3,=h==================  
3,77070100100700ff@1,Current consumption,W,Power_curr,2  
3,=h -------------------------------  
3,=m 10+11+12 @100,Currents L1+L2+L3,A,Curr_summ,2  
3,=m 13+14+15/#3 @100,Voltage L1+L2+L3/3,V,Volt_avg,2  
3,=h==================  
3,77070100240700ff@1,Consumption P1,W,Power_p1,2  
3,77070100380700ff@1,Consumption P2,W,Power_p2,2  
3,770701004c0700ff@1,Consumption P3,W,Power_p3,2  
3,=h -------------------------------  
3,770701001f0700ff@100,Current L1,A,Curr_p1,2  
3,77070100330700ff@100,Current L2,A,Curr_p2,2  
3,77070100470700ff@100,Current L3,A,Curr_p3,2  
3,=h -------------------------------  
3,77070100200700ff@100,Voltage L1,V,Volt_p1,2  
3,77070100340700ff@100,Voltage L2,V,Volt_p2,2  
3,77070100480700ff@100,Voltage L3,V,Volt_p3,2  
3,=h==================  
3,77070100000009ff@#,Service ID,,Meter_id,0  
3,=h--------------------------------  
\#  


**WOLF CSZ 11/300 heater**

\>D  

\>B  
=>sensor95 r  

\>M 1  
+1,3,e,0,2400,EBUS  

1,xxxx0503xxxxxxxxxxxxxxxxss@1,Outside temperature,C,Outsidetemp,0  
1,xxxx5014xxxxxxxxxxuu@1,Romm temperature,C,Roomtemp,0  
1,xxxx0503xxxxxxxxxxxxxxuu@1,Warmwater,C,Warmwater,0  
1,xxxx0503xxxxxxxxxxuu@1,Boiler,C,Boiler,0  
1,03fe0503xxxxxxxxxxxxuu@1,Returns,C,Returns,0  
1,03fe0503xxxxuu@1,Status,,Status,0  
1,03fe0503xxxxxxuu@b3:1,Burner on,,Burner,0  
1,xxxx5017xxxxxxuuuu@16,Solar collektor,C,Collector,1  
1,xxxx5017xxxxxxxxxxuuuu@16,Solar storage,C,Solarstorage,1  
1,xxxx5017xxuu@b0:1,Solar pump on,,Solarpump,0  
\#  
