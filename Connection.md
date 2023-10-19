## Introduction

VARSE is an Android app making use of Bluetooth in order to connect to health devices using the Bluetooth library provided by the Google API's. From version 1.8.5 on, it only offers connections to BLE devices (*Bluetooth Low Energy*). The main objective of VARSE is to be able to measure heart rate variability, and for that it takes into account [[bpm (beats per minute) and rr (time distance between beats)|Info]].

In versions up until 1.8.4, this was achieved using the Scan API, which unfortunately meant that the app had to ask for the BACKGROUND_SCAN, COARSE_LOCATION, and FINE_LOCATION permissions.

- BACKGROUND_SCAN: this permission was used in order to allow the app to scan for devices in the background. Note that you need to create a *thread* in order to do the scanning and prevent the app from freezing at the same time. This means that you automatically need to scan in the background and thus you need this permission. This permission suddenly appeared around Android 10.

- COARSE_LOCATION: it seems that scanning for devices can be used to obtain the location of the device. Around Android 10, the FINE_LOCATION was also needed.

- FINE_LOCATION: scanning for devices means that you can infer the location of your device.

These permissions cannot be asked anymore (unless you justify it very well and even so...), and in API 28 the **CompanionDeviceManager** class was made available for developers. This class does all the heavy lifting of scanning for devices, so you don't have to ask for any permission.

## CompanionDeviceManager issues

The problem with this class is that it is not apparently able to scan for BLE devices and filter by service at the same time. Unfortunately, **StackOverflow** nor the Google's own *bug center* offer any solution.

## Scanning behaviour

This means that VARSE will not attempt to tell **CompanionDeviceManager** to filter by service. Thus, the app will offer connections to any **Bluetooth LE** device in range. VARSE will show later whether it can connect to the device or not. The following sections describe what happens when the user selects *Test HR device* in the *Perform experiment* activity after choosing an LE device.

### Showing that VARSE cannot connect to the device

This mainly happens when you don't really have access to the device, for instance, because you've chosen a device that belongs to another person. VARSE cannot connect to the device because it is, say, showing a passkey to its owner. In any case, you won't see a "connect" status message, and at least after 30 seconds (maybe shorter if the owner kills the connection), you will see the "Disconnect" status message, meaning that VARSE has been disconnected and won't connect.

![VARSE showing disconnection information.](res/varse-scrshot-disconnected.png)

### VARSE connects to the device, but it does not provide the HR service.

VARSE will show the "Connect" status message, and after a few seconds, two messages will appear at the botton of the screen. They show that HR is not supported, meaning that the device does not offer a *Heart Rate Measurement Service* (180D services' short UUID). Since the device does not offer the HR service, it cannot provide HR info (bpms) nor RR info.

![VARSE showing HR is unsupported.](res/varse-scrshot-no_hr_rr_support.png)

### VARSE connects to the device, but it does only provide bpm information.

VARSE will show the "Connect" status message, and after a few seconds, a single message will appear at the botton of the screen. The message reports that RR is not supported, meaning that the app is receiving bpm information from the device, but not the rr information (time distance between heart beats). Thus the bpm information will be shown, but the RR information won't, sporting a placeholder "--" instead.

![VARSE showing RR is unsupported.](res/varse-scrshot-no_rr_support.png)
