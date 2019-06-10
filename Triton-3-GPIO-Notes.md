There are two 10-pin green phoenix connectors, ST2 and ST3, each output is interspersed with a GND on the even numbered pins.  These are the switched voltage outputs, illustrated below:

[[images/triton3_switched_outputs.jpg]]

The outputs called BATTLOAD5,6,7 are direct outputs of the incoming battery voltage switched via a FET, under software control.
The outputs PROGPWR_01, PROGPWR_02, PROGPWR_06, PROGPWR_07 are set at 5V output and sourced through a switching regulator.
The outputs PROGPWR_03, PROGPWR_04 & PROGPWR_05 are set at 11.6V output and sourced through a linear regulator.

There are 4 other BATTLOAD outputs 1-4 available on each of the four serial ports, DB9-pin9:

[[ images/triton3_connectors.jpg ]]

BATTLOAD1 - DB9 JK2-BOT, BATTLOAD2 - DB9 JK2-TOP, BATTLOAD3 - DB9 JK3-BOT, BATTLOAD4 - DB9 JK3-TOP,   

Any output is capable of 1A continuous, 2A peak for 250mS. 
Note the Triton3 has a 5A input fuse.
For 99% of all applications the sum of all active outputs together with CPU consumption never goes beyond 3A peak at any one time.

To switch on/off the outputs and control the watchdog refer to [Triton 3 output control notes](files/Triton3_9260_output_control.pdf "Triton 3 Output Control Notes")
