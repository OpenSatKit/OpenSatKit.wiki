[**OpenSatKit**](https://opensatkit.github.io/) provides a complete desktop solution for learning how to use NASA's open source flight software (FSW) platform called the core Flight System (cFS). The [OSK Quick Start Guide](https://github.com/OpenSatKit/OpenSatKit/blob/master/docs/OSK-Quick-Start-Guide.pdf) is the best place to get an OSK overview and to start using its features. The cFS is a reusable FSW architecture that provides a portable and extendable platform with a product line deployment model.  See the [cFS Community](https://opensatkit.github.io/menu/community.html) for more information. As an open architecture, the cFS can be technically challenging for new users to configure and deploy. The cFS has significant flight heritage, provides a complete set of command and data handling functions required by most spacecraft, and is very reliable, so the return on time invested to learn it is worth it. The primary goals of the kit are to provide a complete cFS system to simplify the cFS learning curve, simplify the cFS deployment, simplify application development and integration into a cFS system, and assist in porting the cFS to a new platform.  The cFS is a complex system so not every cFS feature is covered by the kit.  A conscious effort was made to limit the kit’s complexity while supporting enough cFS functionality to allow a new user to successfully use the cFS with pre-configured applications.

The kit combines three powerful open source tools to achieve these goals: Ball Aerospace Corporation's [COSMOS](http://cosmosrb.com/) command and control platform for embedded systems, NASA's [cFS](https://github.com/nasa/cfs) ( [NASA cFS Homepage](https://cfs.gsfc.nasa.gov/)), and NASA's [42 Simulator](https://github.com/ericstoneking/42). 

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/OSK%20Block%20Diagram.png)

Follow these instructions to get started...

##  1. Install OpenSatKit

To install OpenSatKit, copy and paste the following line in an Ubuntu terminal window to run the installation shell script. Root privilege is required to install and run OpenSatKit.

_**bash &lt;(\wget -qO- https://raw.githubusercontent.com/OpenSatKit/OpenSatKit/vendor/install.sh)**_

**Ubuntu 20.04 LTS is now supported in OSK v2.9!**. COSMOS 4.* became incompatible with Ubuntu 20.04. See COSMOS issues [1169](https://github.com/BallAerospace/COSMOS/issues/1169) and [1171](https://github.com/BallAerospace/COSMOS/issues/1171) for details. OSK's installation script was updated in v2.9 to overcome these issues by installing a libqt4 Personal Package Archive (PPA) repo rock-core. Note this PPA has not been formally validated.

Please be patient, the installation can take around 30 minutes depending upon your internet and computer resources. Note when you try to run 'ruby Launcher' for the first time you'll get en error stating you need to run 'bundle install' which you should do. The 'bundle install' in the installation script doesn't seem to work and this problem is captured in [issue 12](https://github.com/OpenSatKit/OpenSatKit/issues/12).

If you have any problems with the installation don't hesitate to contact <dmccomas63@gmail.com>. OSK has many dependencies that sometime change without notice. Also a ['survey issue'](https://github.com/OpenSatKit/OpenSatKit/issues/59) has been created where you can indicate additional platforms you would like to see supported. The intent of this issue is to be a survey, so indicate support if your desired platform has already been mentioned. 


## 2. Run OpenSatKit

Open a terminal window, change directory to OpenSatKit-master/cosmos, and launch COSMOS by typing "ruby Launcher". Next click the  "cFS Starter Kit" button to launch the OpenSatKit home page.

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/OSK%20Launch%20COSMOS.jpg)

Click the green "Start cFS" button to start the cFS. A new terminal window will open displaying the startup messages. The cFS runs in privileged mode so enter your user password when prompted. This window is not used to interact with the flight software (FSW), it only displays log/event messages written by the FSW. 

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/OSK%20Start%20cFS.jpg)

All interaction with the FSW is through OpenSatKit Windows or the COSMOS command and telemetry server. The screen shot above shows the cFS apps included with the kit.

## 3. Learn the Core Flight System

There are slide decks, videos and exercises for learnng the cFE and for how to write a cFS application. OSK comes pre-configured for a fictitious spacecraft called Simple Satellite(SimSat) that provides context for learning how to configure and use cFS applications to meet a mission's objectives. 
There are slide decks, videos and demos to support learning cFS apps. Learning material is integrated with OSK screens to provide an interactive learning environment that is relevant to a screen's context.

The cFS's 3-tiered architecture is shown below. NASA maintains the [cFS Framework](https://github.com/nasa/cFE) which is released under the Apache 2.0 license. The cFS user community including NASA contributes platform ports and applications.  

![cFS Layer Architecture](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/cFS_Layered_Arch.png)

OSK is considered a cFS Distribution. It's primarily a cFS learning platform but it can also be used as an application development environment and even reconfigured so the COSMOS front end interfaces to a remote target. This is a powerful application technology development environment because it supports a "write once run anywhere the cFS Framework has been ported" paradigm. 

## 4. Manage Applications

OSK comes pre-configured with the following SimSat applications. This 'lollipop' diagram depicts all of the applications communicating on the cFE's Software Bus with some external interfaces identified.  

![SimSat Applications](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/SimSat-Bubble.jpg)

OSK provides tools for adding, removing, and creating new applications. The current OSK community applications include:
 
<table>
  <tr>
    <th>Community Application</th>
    <th>OSK v2.8</th>
    <th>Published</th>
  </tr>
  <tr>
    <td>NASA/Goddard Checksum (CS)</td>
    <td>2.4.1</td>
    <td>2.4.1</td>
  </tr>
  <tr>
    <td>NASA/Goddard Data Storage (DS)</td>
    <td>2.5.2</td>
    <td>2.5.2</td>
  </tr>
  <tr>
    <td>NASA/Goddard File Manager (FM)</td>
    <td>2.5.2</td>
    <td>2.5.3</td>
  </tr>
  <tr>
    <td>NASA/Goddard Housekeeping (HK)</td>
    <td>2.4.1</td>
    <td>2.4.2</td>
  </tr>
  <tr>
    <td>NASA/Goddard Health & Safety (HS)</td>
    <td>2.3.0</td>
    <td>2.3.0</td>
  </tr>
  <tr>
    <td>NASA/Goddard Limit Checker (LC)</td>
    <td>2.1.1</td>
    <td>2.1.1</td>
  </tr>
  <tr>
    <td>NASA/Goddard Memory Dwell (MD)</td>
    <td>2.3.3</td>
    <td>2.3.3</td>
  </tr>
  <tr>
    <td>NASA/Goddard Memory Manager (MM)</td>
    <td>2.4.1</td>
    <td>2.4.1</td>
  </tr>
  <tr>
    <td>NASA/Goddard Stored Command (SC)</td>
    <td>2.5.0</td>
    <td>2.5.0</td>
  </tr>
</table>

## 5. Design Your Mission

Mission design is a complex process with many technical trades. This overview highlights the important steps and their relevance to FSW and the OSK.  It primarily asks questions to help you think about your own situation.  If you are interested in training or consultation services please send an email to <a href="mailto:dmccomas63@gmail.com">OSK Support</a>.
It's helpful to consider both architectural views. The layered view shows that the cFE Framework must be ported to the mission's target platform.

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/OSK%20Layered%20Arch.png)

The lollipop diagram shows which applications need to be developed for a mission. 

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/OSK%20App%20Arch.png)


## A. Concept of operations and system requirements

###    1. What are the primary objectives of the mission?
_The complexity of the FSW solution should correspond to the mission complexity. Maintain a balance between over simplification and “what if” scenarios postulating every conceivable problem or failure. There are challenges with operating and maintaining a remote system that need addressing and the cFS architecture and reusable apps help with many of them.
The robustness, reliability, data retention, and diagnostics should focus on the mission objectives. For example, if it’s a tech demo mission then if possible record all of the relevant data associated with the demo and preserve it across processor resets._

###    2. What is the orbit (or orbits) and what communications will be available for each phase of the mission?
_This will drive the data recording requirements._

###    3. What are the attitude determination and control (ADC) accuracy requirements?
_The ADC accuracy often drives the real-time response and system synchronization requirements. Tight pointing requirements are often because of an instrument that will have similar real-time requirements._

###    4. How long is the mission?
_The duration will influence onboard FSW maintenance and fault detection isolation and recovery requirement (FIDR) requirements_

## B. Hardware architecture
_The processor, memory, and device interface selection criteria, are a combination of mission requirements and other subsystem (non-FSW) design constraints and interfaces. Project managers and engineers make trades between subsystems and far too often Size, Weight, and Power (SWaP) are the dominant trade criteria. FSW should have equal weighting and the entire mission lifecycle should be taken into consideration._

_Use the resources at the [cFS Community](https://opensatkit.github.io/menu/community.html) to understand which platforms are available from the cFS community. You will be responsible for developing the green components platform layer in the layered architecture diagram._

_Once you start using the target board you can still use OSK but you will have to customize the interface between COSMOS and the cFS. The level of effort depends upon the platform’s hardware I/O and operating system. If the board supports Ethernet and the OS supports the IP stack then it is trivial._

## C. Applications and Libraries

_As shown above OSK comes preconfigured with cFS apps (blue) and kit apps (yellow). You can use this environment to configure/test cFS apps for your mission, develop new mission apps, and develop preliminary mission system tests and operations scripts._

_There’s nothing restricting kit apps or libraries from being used for a mission, but note that they have not been formally tested_

_Use the resources at [cFS Community](https://opensatkit.github.io/menu/community.html) to understand which apps are available from the cFS community._

## D. Ground system

_What ground system are you using for FSW development & test, spacecraft integration & test, and operations?_

_If you change ground systems you should define a strategy for command-telemetry definition translations and app table tool migration._
