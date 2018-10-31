**OpenSatKit** provides a complete desktop solution for learning how to use NASA's open source flight software (FSW) platform called the core Flight System (cFS). The cFS is a reusable FSW architecture that provides a portable and extendable platform with a product line deployment model.  As an open architecture, the cFS can be technically challenging for new users to configure and deploy. The cFS has significant flight heritage, provides a complete set of command and data handling functions required by most spacecraft, and is very reliable, so the return on time invested to learn it is worth it. The primary goals of the kit are to provide a complete cFS system to simplify the cFS learning curve, simplify the cFS deployment, simplify application development and integration into a cFS system, and assist in porting the cFS to a new platform.  The cFS is a complex system so not every cFS feature is covered by the kit.  A conscious effort was made to limit the kit’s complexity while supporting enough cFS functionality to allow a new user to successfully use the cFS with pre-configured applications.

The kit combines three powerful open source tools to achieve these goals: Ball Aerospace Corporation's COSMOS command and control platform for embedded systems (http://cosmosrb.com/), NASA's cFS (https://cfs.gsfc.nasa.gov/), and NASA's 42 simulator (https://sourceforge.net/projects/fortytwospacecraftsimulation/).

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/OSK%20Block%20Diagram.jpg)

Follow these instructions to get started...

##  1. Install OpenSatKit

Follow the installation instructions at (https://opensatkit.github.io/journal/Installation-Guide.html).

## 2. Run OpenSatKit

Open a terminal window, change directory to OpenSatKit/cosmos, and launch COSMOS by typing "ruby Launcher". Next click the  "cFS Starter Kit" button to launch the OpenSatKit home page.

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/OSK%20Launch%20COSMOS.jpg)

Click the green "Start cFS" button to start the cFS. A new terminal window will open displaying the startup messages. This window is not used to interact with the flight software (FSW), it only displays logs messages written by the FSW. 

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/OSK%20Start%20cFS.jpg)

All interaction with the FSW is through OpenSatKit Windows or the COSMOS command and telemetry server. The following figure shows the cFS apps include with the kit.

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/OSK%20cFS%20App%20Scr.png)

[OSK Tour](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/docs/OSK_Tour.pdf) Provides an overview of the features. 

## 3. Start learning the Core Flight System

The OpenSatKit User's Guide located in /OpenSatKit/docs is the best place to start learning about how to use the kit to learn about the cFS. Training slides and tutorials will be coming soon... 