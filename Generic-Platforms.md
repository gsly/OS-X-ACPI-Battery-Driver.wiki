You may use this battery driver on most generic platforms that conform to the ACPI standards listed below. The following options are available:
* ACPI 3.x - **_BIF** method: Configure key "**UseExtendedBatteryInformationMethod**" to **false** in Info.plist and install kext.
* ACPI 4.x - **_BIX** method: Configure key "**UseExtendedBatteryInformationMethod**" to **true** in Info.plist and install kext.
* ACPI 5.x - Coming soon

Ensure your ACPI DSDT **_BIF**, **_BIX**, **_BST** methods return data according to the [ACPI specification](http://www.acpi.info/spec.htm). For example DSDT code, see [HP DVx platforms](wiki/HP-DVx-platforms), note however that you will have to determine how your DSDT interfaces to the battery and modify the code accordingly.

This driver polls the battery state by default every 30 seconds. If you wish to override this value to make the system respond to battery events quicker, you can set "**BatteryPollingPeriodOverride**" in the Info.plist to the number of seconds between polls.