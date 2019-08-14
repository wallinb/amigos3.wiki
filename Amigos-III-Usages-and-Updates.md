# Overview 
The amigos III software is written extensively using python 2.6. 
The Titron board run on Linux, thus some functionality can only be accessed using bash scripting language. In the code, it can then be seen that some of the python function execute shell commands in the background. It is also worthy to note that, most libraries used could not be installed on the system because this is a consumerized Linux kernel that does not support Advanced Package Tool and does not have one of its own. To circumvent this, the libraries are copied as a whole and dump into the amigos III app files  As one could ask, why did we update the python to the newest version? This is a not worthy risk to take as the board was not designed to support the new version of python.


# IP Table  
Here are the IPs for the peripheral that are using Ethernet communication protocol. The ports are not needed to establish any communication, however, the CR1000x has a dedicated port which is required for the python library to be able to query the data from the server.  

|  IP| Equipment | port|  
|------------|-------------|---------|  
|192.168.0.108|Camera|80|  
|192.168.0.80|Tritron|22|  
|192.168.0.30|CR1000x|6785|  
|192.168.0.1|IP6600 |B|

* The IPs has been changed to the range 192.168.0.*  
* Camera IPs have not been updated  

# Solar Reading  
To start reading, the 5 voltage regular switch must be first enabled. The switch in at index 0x02 and bit 0x03.
To anable it, run:
```
echo 0x02 > /sys/class/gpio/pwr_ctl/index
echo 0x03 > /sys/class/gpio/pwr_ctl/data  
```  

To disable it, run:  
```
echo 0x02 > /sys/class/gpio/pwr_ctl/index
echo 0x00 > /sys/class/gpio/pwr_ctl/data
```  

Note: This will switch off all the pin at the index 0x02. There should no issue on other sensors as the only sensor at pins index 0x02 is the solar sensor.  
 
To read the voltage at pin 4 do :  

```
echo 0 > /sys/class/gpio/mcp3208-gpio/index
cat /sys/class/gpio/mcp3208-gpio/data
```  

To read the solar sensor on pin 6, do
```
echo 1 > /sys/class/gpio/mcp3208-gpio/index
cat /sys/class/gpio/mcp3208-gpio/data  
```  

The voltage reading from the pins are hex formal with mVolt as unit and would need to be converted into decimal.
# Usages
The commands in the table below are available to run the amigos software of the Triton. It is important to note that not all the commands are available at this time  

## Legends :
(-) Available  
(x) Not Available  

## Commands Table


|  Short cmd | Long cmd | Description|Avail|
|------------|----------|-------------|---|
 | schedule|              |View all pending schedule  |x|
  |-s| --summer|          View summer schedule | x|
 | -w| --winter  |        View winter schedule  |x|

|  Short cmd | Long cmd | Description|Avail|
|------------|----------|-------------|----|
|Read weather:  | |show weather data  |x|
  |weather |             | View all data saved  |x|
  |-a |                   |Show actual weather|x| 

|  Short cmd | Long cmd | Description|Avail|
|------------|----------|-------------|---|
|Set Watchdog: | |Change watchdog setup |-| 
  |watchdog  || Set watchdog to 1h cycle  |-|
  |-u|--update | update the watchdog cycle|-|  
  |-sl| --sleep | Put board to sleep |-| 
  |-d| --deactivate |deactivate watchdog from auto update  |-|

|  Short cmd | Long cmd | Description|Avail|
|------------|----------|-------------|---|
|Power Control:  ||Control power on gpio pins  |-|
  |power |              |  Need one of the secondary arguments bellow  |-|
  |-r_on| --router_on |   Router on  |-|
  |-r_off| --router_off | Router off  |-|
  |-g_on| --gps_on |      GPS on  |-|
  |-g_off| --gps_off |    GPS off |-| 
  |-w_on| --weather_on  | Weather station on  |-|
  |-w_off| --weather_off | Weather station off |-| 
  |-off| --power_off |  power down all peripherals and shut off the board|-|  
  |-on| --power_on |      power up all peripherals  |-|


|  Short cmd | Long cmd | Description|Avail|
|------------|----------|-------------|---|
|Control Camera:|  |Control camera position, take pictures and more |-|
 | camera       ||         Required a secondary command  |-|
 | -t      |--tilt|         Tilt lcamera. Required a tilt value in degree 0 to 45 or 0 to -45  |-|
 |-p   |--pan|   Pan camera. Required a pan value in degree 0 to 180 or 0 to -180|-|
 |-snap      |--snapshot|         Take a snapshop. Pictures are saved in the picture folder  |-|
 | -z   |--zoom|         zoom in. required a zoom value in percent |-|
 | -combo |--combine_move| make combined move. The commad required pan,tilt,zoom (in that order) values separate by comma. Ex: 40,-10,60 |-|


|  Short cmd | Long cmd | Description|Avail|
|------------|----------|-------------|---|
|Help:  ||show help menu |-| 
  |-h| --help|            Show this menu |-| 


The amigos' commands are made easy to remember, it uses the python 2.6 argument parser library. As of now, software can be run just by typing amigos from any directory on the tritron. as showed below:  
Ex: to take a snapshot run:   

``` 
amigos camera -snap  
``` 

# SBD Messages Key
## Weather Array Elements
WX:[0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15]  
  
0 - Wind Direction Average (Degrees)  
1 - Wind Speed Average (m/s)  
2 - Air Temperature (Celsius)  
3 - Relative Humidity (%RH)  
4 - Air Pressure (hPa)  
5 - Rain Accumulation (mm)  
6 - Rain Duration (s)  
7 - Rain Intensity (mm/h)  
8 - Hail Accumulation (hits/cm^2)  
9 - Hail Duration (s)  
10 - Hail Intensity (hits/cm^2/hour)  
11 - Rain Peak Intensity (mm/h)  
12 - Hail Peak Intensity (hits/cm^2/hour)  
13 - Vaisala Heating Temperature (Celsius)  
14 - Vaisala Heating Voltage (Volts)  
15 - Vaisala Supply Voltage (Volts)  

## Solar Array Elements
SO:[0,1]  
  
0 - Solar Sensor 1 Reading (milivolts)  
1 - Solar Sensor 2 Reading (milivolts)  
 
## CR Array Elements
CR:[0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21]  
  
0 - Date Time  
1 - Battery Voltage (Volts)  
2 - CR Internal Temp (Celsius)  
3 - Resistance 40 Meter Therm (ohm)  
4 - Resistance 6 Meter Therm (ohm)  
5 - Resistance 10 Meter Therm (ohm)  
6 - Resistance 20 Meter Therm (ohm)  
7 - Resistance 2.5 Meter Therm (ohm)   
8 - Resistance 4.5 Meter Therm (ohm)    
9 - Resistance 6.5 Meter Therm (ohm)  
10 - Resistance 8.5 Meter Therm (ohm)   
11 - Temp 6 Meter Therm (Celsius)  
12 - Temp 10 Meter Therm (Celsius)  
13 - Temp 20 Meter Therm (Celsius)  
14 - Temp 40 Meter Therm (Celsius)  
15 - Temp 2.5 Meter Therm (Celsius)  
16 - Temp 4.5 Meter Therm (Celsius)  
17 - Temp 6.5 Meter Therm (Celsius)  
18 - Temp 8.5 Meter Therm (Celsius)  
19 - Snow Height Distance from Ground (meters)  
20 - Snow Height Quality  
21 - Snow Height Temp-Corrected Distance (meters)  

## Seabird Array Elements
SB:[0,1,2,3,4]  
  
0 - Temperature (Celsius)  
1 - Conductivity (S/m)  
2 - Pressure (dbar)  
3 - Date (Day Month Year)  
4 - Hour when Reading was Taken  

## Aquadopp Array Elements
AQ:[0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22]  
  
0 - Month  
1 - Day  
2 - Year  
3 - Hour  
4 - Error Code  
5 - Status Code  
6 - Velocity Beam 1/X/East (m/s)  
7 - Velocity Beam 2/Y/North (m/s)  
8 - Velocity Beam 3/Z/Up (m/s)  
9 - Amplitude Beam 1 (counts)  
10 - Amplitude Beam 2 (counts)  
11 - Amplitude Beam 3 (counts)  
12 - Battery (Volts)  
13 - Sound Speed (m/s)  
14 - Heading (degrees)  
15 - Pitch (degrees)  
16 - Roll (degrees)  
17 - Pressure (dbar)  
18 - Temperature (Celsius)  
19 - Analog Input 1 (counts (0-65536))  
20 - Analog Input 2 (counts (0-65536))  
21 - Speed (m/s)  
22 - Direction (degrees)  

# Weekly/Daily Updates  

## 05/27/2019
- Updated the GPS data collection script by adding new functions to save the nmea language data to the tritron as .log file. 
- Set the amigos III module 3 network, startup file, and more to match the amigos III module 1
- Set up the GPS module on the Amigos III module 3 to the specs to output data in binex and nmea language through the port b to the serial port ttyS0 of the titron. 
- Tested the connection of the weather station to the amigos III module 3 (working fine after been fixed by Tim).
## week of 06/02/2019  
- Write cpp code for the camera using onvif protocol  
- Debug the onvif python code for the camera.  
- Wrote python code for the camera to solve the memory issue encounter while running the initial code on the board  
- Tested the new python code on the tritron board. The test was successful. The code consumes about 15 Mo of ram memory versus the 70 Mo ram initially (which crash the board). It took 5s for the tritron to take a picture, 15s to from position x=180,y=-90 to x=0,y=0 and 25s to execute above operation combined. The camera code is considered completed and is ready for use to set scheduling events and more. I was noticed that the zoom function of the camera can only work on absolute move set up. That is the camera cannot zoom when  
 operating  on relative move set up  
- Updated the IP address of all camera to 192.168.1.108. The password of all the cameras is the same.  
- Created a new pull request for a merger to the master branch.  
- ### Remarks: 
- The camera rotates 360 degrees in the pan direction, 0 to 180 degrees and 0 to 180 The position x=0 and y=0 is located at the cable connection on the camera. The tilt movement happened with 0 to 45 degrees and 0 to -45 degrees. At 0 degree in the tilt, the camera lens faces the horizontal (straight) direction and -45 is upward while 45 is downward.  
## Week of 06/09/2019  
- Updated firmware on GPS module of amigos A
- Updated the power management GPIO script  
- Tested the CR1000x python library with success on Linux desktop   
- Restructured the GitHub file for better workflow  
- Set up all the amigos' module to run the current code (cron, network, file system)
- Tested the cr1000x library on the Tritron board and Designed a mock test for Monday 17th demo.
- Updated the GPS module code to allow quick lookup of the geographic location.
- Updated the cr1000x python library for better integration into the Tritron board.
- Tested the cr1000x library on the Tritron board 
## Week of 06/16/2019  
- On Monday the team tried the mock test of the equipment without success because of the weather
- Start work on the Iridium. Was able to send sdb messages using python on a Linux laptop
- Set up the IP6600 device according to the configuration received from Bruce.
- Debug the Iridium to allow communication on the Tritron without success
- Figure out how to send commands to the GPS module  and started the rewrite of the GPS code 
- Start scheduling script to allow the cold test in the upcoming week
- Tried with the team on new equipment test on Thursday.  
## Week of 06/23/2019  
- Wrote the Cold test schedule 1 and 2
- Rewrote GPS script to improve performance
- Reconfigured the watchdog module to improve performance (save 21 Mb ram memory )
- Created a script to allow onboard temp and humidities to be retrieved
- Integrated the Vaisala, solar sensor, cr1000x.
- Wrote scheduler script for summer and winter schedule for easy configuration by the team
- Updated the IPs of the devices from 192.168.1.* range to 192.168.0.* 
## Week of 06/30/2019  
- All GPS firmware up to date
- complete redesign of amigos system logging 
- Update software on amigos A and C
- Troubleshoot the iridium SBD communication
- fix bug in the amigos software and debug software for issues encountered at cold temp