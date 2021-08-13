# AMIGOS3A iridium modem


# Setup instructions

Some setup needs to be done to enable communication with the iridium modem from the Triton board e.g. disable hardware handshaking.

1. Connect to the modem over serial:

    picocom -b 115200 /dev/ttyUSB0

1. Then issue these commands:

    at&d0
    at&k0
    at&w0


# Communicating from the Triton board

1. Enable serial TXD

    echo 2 > /sys/class/gpio/pwr_ctl/index
    echo 0x02 > /sys/class/gpio/pwr_ctl/data

1. Turn on iridium

    echo 1 > /sys/class/gpio/pwr_ctl/index
    echo 0x10 > /sys/class/gpio/pwr_ctl/data

1. Communicate with minicom or pyserial e.g.

    minicom -s 115200 /dev/ttyS1


## Configuration 

Output of `at&v?`

```
ACTIVE PROFILE:
E0 L2 M1 Q0 V1 W0 X4 Y0 &C1 &D0 &G0 &J0 &K0 &P0 &Q5 &R0 &S0 &X0
S00:000 S01:000 S02:043 S03:013 S04:010 S05:008 S06:004 S07:050
S08:004 S09:006 S10:014 S12:050 S14:168 S16:000 S18:000 S21:032
S22:246 S23:061 S25:005 S26:000 S27:009 S121:001S122:000S127:000
STORED PROFILE 0:
E0 L2 M1 Q0 V1 W0 X4 Y0 &C1 &D0 &G0 &J0 &K0 &P0 &Q5 &R0 &S0 &X0
S00:000 S14:168 S18:000 S21:032 S22:246 S23:061 S25:005 S26:000
S27:009 S121:001S122:000S127:000
STORED PROFILE 1:
E1 L2 M1 Q0 V1 W0 X4 Y0 &C1 &D2 &G0 &J0 &K3 &P0 &Q5 &R0 &S0 &X0
S00:000 S14:170 S18:000 S21:048 S22:246 S23:061 S25:005 S26:000
S27:009 S121:001S122:000S127:000
```
