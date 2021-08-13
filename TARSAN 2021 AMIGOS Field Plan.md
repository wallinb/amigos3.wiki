# 2021 TARSAN AMIGOS Field Tasks


## AMIGOS3A - Cavity Camp


### Download seabird and aquadopp data

Upon reaching the towers one of the first tasks will be downloading the data from the ocean sensors for the periods when data could not be retrieved by the tower.

Gaps:

AMIGOS3A (Cavity):

* 2020/05/28 - 2020/09/07
* 2021/03/27 - present

AMIGOS3C (Channel):

* 2020/08/07 - 2020/09/07
* 2021/03/31 - present

The download rate over IMM is 9600 baud which effectively means on the order of ~5 samples per second.

Seabird sampling rate: every 10 minutes

Aquadopp sampling rate: every hour


#### Seabird data

1. Open the orange imm box via 2 latches
1. Realease both ends of steel cable by loosening the large screws on terminal blocks
1. Feed the steel cable ends into the manual IMM box (orange box similar to that on tower, but with IMM mounted inside)
1. Plug a computer usb to serial cable into your computer and the serial port inside the manual IMM box
1. Attach a 9v battery to the power leads in the manual IMM box
1. Test for communication with the IMM

    (laptop) python check_imm.py

If all goes well this will display the IMM configuration, status, and perform a discovery routine on the line. If there is no response, check all connections, and disconnect battery for 30 seconds before retrying.
1. Test for communication with the first seabird (device-id 05):

    (laptop) python seabird.py status --device-id 05

If communication is established, this will report the status of the seabird. Note the value within the `Samples` element

    <Samples>N</Samples>

N will be the sample number of the most recent sample. You will need this value in the next step.
1. Translate the daterange you wish to download into a sample range

    (laptop) python daterange_to_sample_numbers.py --last-sample N --start YYYYMMDD --end YYYYMMDD

1. Download the sample range

    (laptop) python seabird.py download --device-id 05 --start N_start --end N_end

1. If the previous step fails at any point, recheck connections, disconnect the 9v battery for 30 seconds and restart. It should continue from where it left off.
1. Repeat with device-ids 06 and 07

TODO Complete these scripts and instructions


#### Aquadopp data

1. Open the orange imm box via 2 latches
1. Realease both ends of steel cable by loosening the large screws on terminal blocks
1. Feed the steel cable ends into the manual IMM box (orange box similar to that on tower, but with IMM mounted inside)
1. Plug a computer usb to serial cable into your computer and the serial port inside the manual IMM box
1. Attach a 9v battery to the power leads in the manual IMM box
1. Test for communication with the IMM

    (laptop) python check_imm.py

If all goes well this will display the IMM configuration, status, and perform a discovery routine on the line. If there is no response, check all connections, and disconnect battery for 30 seconds before retrying.
1. Test for communication with the first seabird (device-id 20):

    (laptop) python aquadopp.py status --device-id 20

If communication is established, this will report the status of the seabird. Note the value within the `Samples` element

    <Samples>N</Samples>

N will be the sample number of the most recent sample. You will need this value in the next step.
1. Translate the daterange you wish to download into a sample range

    (laptop) python daterange_to_sample_numbers.py --last-sample N --start YYYYMMDD --end YYYYMMDD

1. Download the sample range

    (laptop) python seabird.py download --device-id 05 --start N_start --end N_end

1. If the previous step fails at any point, recheck connections, disconnect the 9v battery for 30 seconds and restart. It should continue from where it left off.
1. Repeat with device-ids 22 and 24

TODO Complete these scripts and instructions


### Access tower upper components

Likely need to Lower the tower to access the upper components (if necessary).


### Recover SD card and swap in "testing" SD card

1. Enable the debugger serial port by putting in place the JMP5 jumper on the Triton main board
1. Connect to AMIGOS via serial port usb cable

    (laptop) make serial-con

And login with root credentials.
1. Shutdown the tower

    (amigos) honcho system --shutdown

1. Disconnect the power cable to the white box
1. Remove the SD card from the Triton board by pressing it in gently until it clicks and pops out
1. Install the "test" SD card in its place
1. Reconnect the power cable to the white box

With the "test" card in place, the tower will boot up in an idle state with the ethernet hub powered. This allows you to connect an ethernet cable to the 'comp' port and your laptop to connect via ssh

    (laptop) make ssh-con


### Troubleshoot/replace IMM

1. Test the IMM
Login in to the AMIGOS (e.g. via ethernet and SSH) and run

    (amigos) honcho imm --repl

If/when you see a prompt '>' type 'GetSD' and hit enter. You should see status information of the IMM module. If there is an error or nothing happens for more than 15 seconds, there is an issue with the IMM and/or its connection to the Triton.

1. See walkthrough in [[files/Repair visit to AMIGOS.pdf]])
1. Repeat the test in 1.


### Troubleshoot/replace CRX

1. Testing the CRX
Login in to the AMIGOS (e.g. via ethernet and SSH) and run

    (amigos) honcho crx --run

If working, the log will show communication/data retrieved from the cr1000x and a timestamped data sample will be appended to '/media/mmcblk0p1/data/crx/CRX.log'.

The CR1000X is located inside the battery box, so troubleshooting it may need to wait until it is accessible. Besides visually checking connections and module, you can check that it is recieving power on its power terminals. Power can be manually switched on with the command

    (amigos) honcho gpio --crx-on


### Troubleshoot/replace snow height

The snow height sensor logs data through the CR1000X so testing is similar. The last field in the CRX sample is the height measurement in meters.

1. Testing the CRX
Login in to the AMIGOS (e.g. via ethernet and SSH) and run

    (amigos) honcho crx --run

If working, the log will show communication/data retrieved from the cr1000x and a timestamped data sample will be appended to '/media/mmcblk0p1/data/crx/CRX.log'.


### Install deployment SD card

Once troubleshooting steps are complete, the last step is to install the new deployment SD card. When installed, and the tower is powered, it should then run in normal autonomous mode.

1. Shutdown the tower

    (amigos) honcho system --shutdown

1. Disconnect the power cable to the white box
1. Remove the SD card from the Triton board by pressing it in gently until it clicks and pops out
1. Install the "test" SD card in its place
1. Reconnect the power cable to the white box

Note: this will make the 'comp' ethernet connection unusable. Any further interaction will need to use the serial debugger connection on the Triton board.


### Remove the JMP5 jumper

This disables the serial debugger on the Triton, and saves a small amount of power.

1. Shutdown the tower

    (amigos) honcho system --shutdown

1. Disconnect the power cable to the white box
1. Remove the JMP5 jumper
1. Reconnect the power cable to the white box


### Raise tower

Before raising the tower, an 'access' ethernet cable can remain attached to the 'comp' port to verify operation. This connection will not generally be active, however, only during the time the tower turns on the hub for a task. You can connect with your computer and run the simple 'utils/ping_amigos.py' script for ~1 hour to see if the connection becomes active during that time (it generally should around the top of the hour).

    (laptop) python utils/check_amigos_deployment.py

The output should show the running processes and attempt to make a snapshot of the SD card data on your computer.

TODO Write this script - waits in a loop for the ethernet to connect, then runs `ps` remotely and then `make backup` locally.


## AMIGOS3C - Channel Camp


### Download seabird and aquadopp data


#### Seabird data

Same instructions as AMIGOS3A, except device ids 08, 09, and 80


#### Aquadopp data

Same instructions as AMIGOS3A, except device ids 21, 23, and 25


### Access tower upper components

Same instructions as AMIGOS3A


### Recover SD card and swap in "testing" SD card

Same instructions as AMIGOS3A


### Troubleshoot/replace IMM

Same instructions as AMIGOS3A


### Troubleshoot/replace router

See walkthrough in [[files/Repair visit to AMIGOS.pdf]])

To test further you can try and upload a file

    (amigos) touch /media/mmcblk0p1/upload/test_file
    (amigos) honcho upload --run

Which will take a few minutes to run and should indicate success/failure in the end. More insight may be gained by viewing the router logs. To view them, connect via ssh and run

    (amigos) honcho gpio --rtr-on --ird-on

This will turn on the router and iridium modem. Next navigate in your browser to 192.168.0.1, login with the ''admin' credentials.

TODO Complete instructions for getting logs from IP6600 interface


### Troubleshoot/replace snow height

Same instructions as AMIGOS3A


### Troubleshoot/replace SOL

Inspect the solar sensor connections and replace module if necessary.

1. Testing the solar sensors
Login in to the AMIGOS (e.g. via ethernet and SSH) and run

    (amigos) honcho sol --run

If working, the log will show communication/data retrieved from the light sensors and a timestamped data sample will be appended to '/media/mmcblk0p1/data/sol/SOL.log'.


### Install deployment SD card

Same instructions as AMIGOS3A


### Remove the JMP5 jumper

Same instructions as AMIGOS3A


### Raise tower

Same instructions as AMIGOS3A
