# Welcome to the OS-X-ACPI-Battery-Driver wiki!

The following implements an Advanced Configuration and Power Interface (ACPI) based battery manager kernel extension (kext/driver) for laptops. It should work correctly on any laptop that correctly implements the ACPI standard DSDT methods as defined in the Advanced Configuration and Power Interface Specification 4.0a. Reference documents used:
* [Advanced Configuration and Power Interface (ACPI) Specification 4.0a](http://www.acpi.info/spec.htm)
* [System Management Bus (SMBus) 2.0](http://smbus.org/specs/)
* [Smart Battery System (SBS) 1.1](http://www.sbs-forum.org/specs/)

The driver has both generic and HP specific functionality that is configurable and it will probably work on all platforms that properly implement the **_BST**, **_BIF** and/or **_BIX** methods in their DSDT. Therefore, there are several installation methods available:

* [Generic platforms](wiki/Generic-platforms)
* [HP DVx platforms](wiki/HP-DVx-platforms)