# Welcome to the AMIGOS Remote Measurement System Wiki!

## AMIGOS Mk. I and II

The AMIGOS I and II systems have been actively operational at multiple sites in Antarctica. For a good overview of these systems and science see the 2013 [paper](https://www.igsoc.org/journal/59/214/j12J170.pdf).

## AMIGOS Mk. III

The AMIGOS Mk. III system is under active development by the AMIGOS team:  

|||
|--------------|--------------|
| Ted Scambos| Skylar Edwards|
| Timothy White| Ryan Weatherbee|
|Bruce Wallin| Coovi Meha|
| Rob Bauer| Sid Arora|
|Raymie Fotherby|Jack Soltys|
|-|-|


### Hardware

* [EMAC Atmel ARM9 Jazelle AT91SAM9260 200Mhz Processor based System on Module](http://www.emacinc.com/products/system_on_module/SoM-9260M)
* EMAC built custom carrier board "Triton 3"
    - 10 software-switched DC power outputs: 
        + 3 supply voltage pass-thru (FET-controlled)
        + 4 5V regulated
        + 3 11.6V regulated
        + All can supply 1A continuous, 2A for 250ms max
    - JTAG for debug, including real-time trace
    - 4 DB9 serial ports (also with software-switchable supply voltage pass through)
    - 1 RJ45 ethernet port
    - 2 USB 2.0 ports
    - Onboard sensors:
        + SHT15 humidity/temperature sensor
        + Accelerometer
    - Onboard PIC based watchdog timer
    - 4 A/D Channel 10-bit Analog-to-Digital Converter

#### Peripherals
##### Instruments

* Vaisala WXT530 weather instrument
* Campbell Scientific CRX1000
    - Thermistor array
    - SR50A-L Ultrasonic distance sensor
* Silixa fiber optic temperature system
* PTZ Camera (TBD)
* TopCon GPS
* Light meters
* Seabird IMM

##### Other

* Hirshmann Spider II 8TX EEC Switch
* DCP IP6600 Router
* Iridium modem A3LA-R
* Flexcharge solar panel controller + wind turbine controller

### Software

#### Operating System

[EMAC OpenEmbedded Linux 4.0 (stable-2009)](http://wiki.emacinc.com/wiki/EMAC_OpenEmbedded_Fact_Sheet)

```
$uname -a
Linux som9260 2.6.28 #126 PREEMPT Fri Feb 15 11:56:54 CST 2013 armv5tejl unknown
```
#### SDK

EMAC provides a development [SDK](http://wiki.emacinc.com/wiki/Getting_Started_with_the_EMAC_OE_SDK)

### Useful links

* [EMAC products wiki](http://wiki.emacinc.com/wiki/Product_wiki)
* [Topcon GNSS Reciever Interface Language manual](https://gpscope.dt.insu.cnrs.fr/parc_mobile/Document/GRIL_rm.pdf)
* [Vaisala WXT530 User Guide](https://www.vaisala.com/sites/default/files/documents/WXT530-Users-Guide-M211840EN.pdf)
* [Iridium Short Burst Data Service Developers Guide](http://www.your-data-our-care.com/download/IRDM_IridiumSBDService.pdf)
* [Iridium A3LA-RS Manual](http://www.nalresearch.com/Info/General%20Description%20of%20Model%20A3LA-RS%20(TN2012-02-V1.0).pdf)
* [IP6600 Manual](https://www.dcbnet.com/manuals/IP6690manual.pdf)
