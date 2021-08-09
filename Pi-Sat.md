This page provides a brief overview of how OSK is designed is designed to work with the OSK PiSat repository. The OSK PiSat Guide(TBD) goes into much more detail.

A separate [OSK Pi-Sat Distribution](https://github.com/OpenSatKit/pi-sat) is maintained that can be installed on multiple versions of the Raspberry Pi. The distribution contains instructions for how to configure the Raspbian operating system so the Pi can be controlled by OSK’s COSMOS ground system over WiFi. The figure below shows OSK’s main Pi-Sat screen, a custom Pi-Sat sensor data screen, and two example Pi-Sat configurations. The top configuration is a low-cost [CanaKit](https://www.canakit.com/) that uses a Raspberry Pi 3B and the lower configuration with the Pi-Sat display is a custom configuration developed by Alan Cudmore at the NASA GSFC that uses a Pi Zero. 

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/osk-pisat-wifi-A.png)

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/osk-pisat-wifi-B.png)

The PiSat distribution contains a minimal set of OSK apps that provide a cFS app runtime environment and file management/transfer services.  cFS apps are intentionally not used to avoid the use of binary tables.   All OSK apps use JSON tables. The distribution includes a Pi I/O library written in C so users can write new cFS apps in C or C++. 

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/osk-pisat-app-model.png)

