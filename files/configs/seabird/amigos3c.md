# AMIGOS3C Seabirds

Device ids: 08, 09, 80


## 08

Output of `#08GetCD` and `#08GetSD`

```
<RemoteReply><ConfigurationData DeviceType='SBE37IMP' SerialNumber='03721008'>
   <PressureInstalled>yes</PressureInstalled>
   <SampleDataFormat>converted engineering</SampleDataFormat>
   <TemperatureUnits>Celsius</TemperatureUnits>
   <ConductivityUnits>S/m</ConductivityUnits>
   <PressureUnits>Decibar</PressureUnits>
   <OutputTemperature>yes</OutputTemperature>
   <OutputConductivity>yes</OutputConductivity>
   <OutputPressure>yes</OutputPressure>
   <OutputSalinity>no</OutputSalinity>
   <OutputSV>no</OutputSV>
   <OutputSC>no</OutputSC>
   <SCCoeff>0.0200</SCCoeff>
   <OutputTime>yes</OutputTime>
   <TxSampleNumber>yes</TxSampleNumber>
   <SampleInterval>6</SampleInterval>
   <MinCondFreq>3115.0</MinCondFreq>
   <RS232BaudRate>9600</RS232BaudRate>
   <LegacyMode>no</LegacyMode>
   <CompatibleMode>no</CompatibleMode>
</ConfigurationData>

<StatusData DeviceType='SBE37IMP' SerialNumber='03721008'>
   <DateTime>2020-01-12T02:07:22</DateTime>
   <EventSummary numEvents='2'/>
   <Power>
      <vMain>13.48</vMain>
      <vLith> 3.05</vLith>
   </Power>
   <MemorySummary>
      <Bytes>8310</Bytes>
      <Samples>554</Samples>
      <SamplesFree>558686</SamplesFree>
      <SampleLength>15</SampleLength>
   </MemorySummary>
   <AutonomousSampling>no, stop command</AutonomousSampling>
</StatusData>
```


## 09

Output of `#09GetCD` and `#09GetSD`

```
<ConfigurationData DeviceType='SBE37IMP' SerialNumber='03721009'>
   <PressureInstalled>yes</PressureInstalled>
   <SampleDataFormat>converted engineering</SampleDataFormat>
   <TemperatureUnits>Celsius</TemperatureUnits>
   <ConductivityUnits>S/m</ConductivityUnits>
   <PressureUnits>Decibar</PressureUnits>
   <OutputTemperature>yes</OutputTemperature>
   <OutputConductivity>yes</OutputConductivity>
   <OutputPressure>yes</OutputPressure>
   <OutputSalinity>no</OutputSalinity>
   <OutputSV>no</OutputSV>
   <OutputSC>no</OutputSC>
   <SCCoeff>0.0200</SCCoeff>
   <OutputTime>yes</OutputTime>
   <TxSampleNumber>yes</TxSampleNumber>
   <SampleInterval>6</SampleInterval>
   <MinCondFreq>3213.6</MinCondFreq>
   <RS232BaudRate>9600</RS232BaudRate>
   <LegacyMode>no</LegacyMode>
   <CompatibleMode>no</CompatibleMode>
</ConfigurationData>

<StatusData DeviceType='SBE37IMP' SerialNumber='03721009'>
   <DateTime>2020-01-12T02:10:03</DateTime>
   <EventSummary numEvents='1'/>
   <Power>
      <vMain>13.48</vMain>
      <vLith> 3.08</vLith>
   </Power>
   <MemorySummary>
      <Bytes>6015</Bytes>
      <Samples>401</Samples>
      <SamplesFree>558839</SamplesFree>
      <SampleLength>15</SampleLength>
   </MemorySummary>
   <AutonomousSampling>no, stop command</AutonomousSampling>
</StatusData>
```

## 80

Output of `#80GetCD` and `#80GetSD`

```
<ConfigurationData DeviceType='SBE37IMP' SerialNumber='03720780'>
   <PressureInstalled>yes</PressureInstalled>
   <SampleDataFormat>converted engineering</SampleDataFormat>
   <TemperatureUnits>Celsius</TemperatureUnits>
   <ConductivityUnits>S/m</ConductivityUnits>
   <PressureUnits>Decibar</PressureUnits>
   <OutputTemperature>yes</OutputTemperature>
   <OutputConductivity>yes</OutputConductivity>
   <OutputPressure>yes</OutputPressure>
   <OutputSalinity>yes</OutputSalinity>
   <OutputSV>no</OutputSV>
   <OutputSC>no</OutputSC>
   <SCCoeff>0.0200</SCCoeff>
   <OutputTime>yes</OutputTime>
   <TxSampleNumber>yes</TxSampleNumber>
   <SampleInterval>6</SampleInterval>
   <MinCondFreq>3173.9</MinCondFreq>
   <RS232BaudRate>9600</RS232BaudRate>
   <LegacyMode>no</LegacyMode>
   <CompatibleMode>no</CompatibleMode>
</ConfigurationData>

<StatusData DeviceType='SBE37IMP' SerialNumber='03720780'>
   <DateTime>2020-01-12T02:09:00</DateTime>
   <EventSummary numEvents='4'/>
   <Power>
      <vMain>13.46</vMain>
      <vLith> 3.04</vLith>
   </Power>
   <MemorySummary>
      <Bytes>5685</Bytes>
      <Samples>379</Samples>
      <SamplesFree>558861</SamplesFree>
      <SampleLength>15</SampleLength>
   </MemorySummary>
   <AutonomousSampling>no, stop command</AutonomousSampling>
</StatusData>
```
