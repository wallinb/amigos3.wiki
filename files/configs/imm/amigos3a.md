# AMIGOS3A IMM

This is the orange box mounted on the AMIGOS3A tower (Cavity Camp).


## Setup steps

1. Disable signal detector

        SetEnableSignalDetector=0
        
1. Disable prompt

        SetEnablePrompt=0

1. Disable echo

        SetEnableEcho=0

1. Enable host serve on powerup mode

        SetEnableHostServeOnPwrup=1


## Config

Output of `GetCD` command:

```
<ConfigurationData DeviceType='SBE90554 IMM' SerialNumber='70005393'>
<Settings ConfigType='2'
DebugLevel='2'
BaudRate='9600'
HostID='Host ID not set'
GdataStr='GDATA'
HostPrompt='x'
ModemPrompt='IMM>'
DeviceID='93'
EnableHostFlagWakeup='0'
EnableHostFlagConfirm='0'
EnableHostFlagTerm='0'
EnableSerialIMMWakeup='1'
EnableHostPromptConfirm='1'
EnableHostServeOnPwrup='0'
EnableAutoIMFlag='1'
EnablePrompt='0'
EnableHostWakeupCR='1'
EnableHostWakeupBreak='0'
EnableEcho='1'
EnableSignalDetector='1'
EnableToneDetect='0'
EnableFullPwrTX='0'
EnableBackSpace='1'
EnableGDataToSample='0'
EnableStripHostEcho='0'
EnableBinaryData='1'
SerialType='1'
TermToHost='254'
TermFromHost='254'
SerialBreakLen='5'
MaxNumSamples='40'
GroupNumber='0'
THOST0='0'
THOST1='5'
THOST2='1000'
THOST3='12000'
THOST4='500'
THOST5='5'
TMODEM2='500'
TMODEM3='18000'
TMODEM4='100'
/>
</ConfigurationData>
```
