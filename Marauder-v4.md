# Marauder v4
The Marauder v4 is the first in the line of standalone Marauder hardware offering WiFi and Bluetooth analysis capabilities with a full user interface controlled via touch display. Included in the hardware is a full power management system which supplies power to the touch display, ESP32 MCU, and battery management circuit

## Marauder
With the onboard ESP32 and Micro SD card slot, users can run the Marauder firmware which allows them access to WiFi and Bluetooth analysis capabilities. For additional information regarding the features of the Marauder firmware, please read the rest of the project wiki. The Marauder v4 uses the `old_hardware` distribution of the Marauder firmware. This is relevant when it comes time to update the firmware.


## Touch Display
This unit features a 2.8" ILI9341 Touch display. The menu and various function of the Marauder firmware may be navigated using screen presses. The main menu features a virtual three button system split into thirds. The top third of the display acts as the UP button. The center third acts as the SELECT button. The lower third acts as the DOWN button. Use the UP and DOWN buttons to highlight the desired menu option and the SELECT button to select it.

## GPS
While the Marauder v4 does not natively include a GPS module, an expansion board can be purchased from [awokdynamics.com](https://awokdynamics.com/products/marauder-gps-modules) which adds this feature. Additional, we have documented the steps necessary to install a GPS Module yourself if you would like. The GPS module is responsible for providing features like location tracking and wardriving.


## Updating Firmware
Firmware for the Marauder v4 can be updated through through the USB port via FZEE Flasher, Spacehuhn Webflasher, Arduino IDE, or via the [SD card slot](https://github.com/justcallmekoko/ESP32Marauder/wiki/SD-Update). For more information regarding firmware updates, please see [Update Firmware](https://github.com/justcallmekoko/ESP32Marauder/wiki/update-firmware).