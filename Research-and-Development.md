This page provides a brief overview of OSK’s research and development structure.  The [OSK  R&D Guide](https://github.com/OpenSatKit/OpenSatKit/blob/master/docs/OSK-QS-RnD.pdf) provides further details on some of the current apps and libraries. The R&D distribution continually evolves so the library and app details are not shown on this page.

OSK’s build system creates a target named ‘sandbox’ that contains a minimal set of OSK apps that that provide a cFS app runtime environment and file management/transfer services. These apps and all of the R&D libraries are loaded during startup.  The R&D apps are not loaded during startup.  The OSK screen shown below provides an interface for adding and removing R&D apps during runtime.  

![](https://github.com/OpenSatKit/opensatkit.github.io/blob/master/img/osk-rnd-app-model.png)
