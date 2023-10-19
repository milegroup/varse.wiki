
## Introduction

Known issues with HR devices.

## Summary table

| Device name                     | Supports HR | RR information |
|---------------------------------|-------------|----------------|
| Wellue POD-2 fingering oximeter |       X     |        X       |
| Polar H7                        |       √     |        √       |
| Polar H10                       |       √     |        √       |
| Polar H10+                      |       √     |        √       |
| eCorSense                       |       √     |        √       |
| Rhythm 24                       |       √     |        X       |
| Garmin Instinct                 |       √     |        X       |

## Details per device

### Wellue POD-2 fingering oximeter

This device offers its heart measurement information through a custom service, meaning that the standard HR measurement service is not supported. VARSE will be able to connect to it, and that will be all.

### Polar H7

Works fine.

After some use, the device is still detected but won't pair. The procedure to recover it is similar to a hard-reset. Open the battery compartiment and remove the battery itself. Unbend a clip and short-circuit both contacts. Put back the battery, close it and try again.

### Polar H10

Works fine.

### Polar H10+

Works fine.

### eCorSense

Works fine.

It perodiocally sent an isolated "5" rr though, which motivated to ignore those RR's under 100.

### Rhythm 24

Measurement of rr does not work.

Note that in its default mode of operation (when you turn it on for the first time), it does not offer RR information, only HR (bpm's). In order to solve this, you need to install its app and change the mode of operation to "heart variability". **Each time you turn it off, you will have to repeat this procedure after turning it on.**

The rr information does not seem valid, either. Although it sends it, it is too esporadic.

### Garmin Instinct

It does only offer HR (bpm's) information, not rr.

Go to *Settings* >> *Sensors* >> *Wrist Heart Rate* and choose "Broadcast Heart Rate", then press the GPS button to start. VARSE will be able to connect and measure the heart rate.
