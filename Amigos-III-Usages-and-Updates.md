# Overview 
The amigos III software is written extensively using python 2.6. 
The Titron board run on Linux, thus some functionality can only be accessed using bash scripting language. In the code, it can then be seen that some of the python function execute shell commands in the background. It is also worthy to note that, most libraries used could not be installed on the system because this is a consumerized Linux kernel that does not support Advanced Package Tool and does not have one of its own. To circumvent this, the libraries are copied as a whole and dump into the amigos III app files  As one could ask, why did we update the python to the newest version? This is a not worthy risk to take as the board was not designed to support the new version of python.


# IP Table  
|  IP| Equipement | port|  
|------------|-------------|---------|  
|192.168.1.108|Camera|-|  
|192.168.1.80|Tritron|-|  
|192.168.1.30|CR100x|(later)|  

# Usages
|  Short cmd | Long cmd | Description|
|------------|----------|-------------|
 | schedule|              |View all pending schedule  |
  |-s| --summer|          View summer schedule | 
 | -w| --winter  |        View winter schedule  |

|  Short cmd | Long cmd | Description|
|------------|----------|-------------|
|Read weather:  | |show weather data  |
  |weather |             | View all data saved  |
  |-a |                   |Show actual weather|  

|  Short cmd | Long cmd | Description|
|------------|----------|-------------|
|Set Watchdog: | |Change watch dog setup | 
  |watchdog  ||            |View running watchdog setting  |
  |-u|--update |         update the watchdog cycle|  
  |-sl| --sleep |         Put board to sleep | 
  |-d| --deactivate |     |deactivate watchdog from auto update  |

|  Short cmd | Long cmd | Description|
|------------|----------|-------------|
|Power Control:  ||Control power on gpio pins  |
  |power |              |  Need one of the secondary arguments bellow  |
  |-r_on|--router_on |   Router on  |
  |-r_off| --router_off | Router off  |
  |-g_on|--gps_on |      GPS on  |
  |-g_off| --gps_off |    GPS off | 
  |-w_on| --weather_on   Weather station on  |
  |-w_off|--weather_off | Weather station off | 
  |-off|--power_off |  power down all peripherals|  
  |-on| --power_on |      power up all peripherals  |

|  Short cmd | Long cmd | Description|
|------------|----------|-------------|
|Control Camera:|  |Control camera position, take pictures and more | 
 | camera       ||         required a secondary command  |

|  Short cmd | Long cmd | Description|
|------------|----------|-------------|
|Help:  ||show help menu | 
  |-h| --help|            Show this menu | 

The amigos commands are made easy to remember, it uses the python 2.6 argument parser library. As of now, software can be run just by typing amigos from any directory on the titron. as showed below:
# Weekly/Daily Updates
## 05/27/2019
- Updated the GPS data collection script by adding new functions to save the nmea language data to the titron as .log file. 
- Set the amigos III module 3 network, startup file, and more to match the amigos III module 1
- Set up the GPS module on the amigos III module 3 to the specs to output data in binex and nmea language through the port b to the serial port ttyS0 of the titron. 
- Tested the connection of the weather station to the amigos III module 3 (working fine after been fixed by Tim).
## 05/28/2019