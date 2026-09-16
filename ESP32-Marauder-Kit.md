# ESP32 Marauder Kit

The ESP32 Marauder Kit combines the official touchscreen PCB and enclosure with a user-supplied Adafruit HUZZAH32 and 3.7 V LiPo battery. Its release binary ends in `_kit.bin`.

![Assembled ESP32 Marauder Kit](https://github.com/justcallmekoko/ESP32Marauder/blob/master/pictures/IMG_3491%20-%20Copy.jpg?raw=true)

## What You Need

Included with the kit:

- Marauder Kit PCB and touchscreen
- 3D-printed enclosure with threaded inserts
- enclosure screws
- documentation card

Provided by the builder:

- [Adafruit HUZZAH32](https://www.adafruit.com/product/3405)
- compatible 3.7 V LiPo battery with JST connector
- soldering equipment for the HUZZAH32 headers

## Assembly

1. Turn the Marauder Kit power switch off.
2. Solder the supplied male headers to the HUZZAH32, keeping them square to the board.
3. Seat the HUZZAH32 fully in the Marauder Kit PCB headers and verify its orientation before applying power.
4. Connect the LiPo battery to the HUZZAH32 JST socket. Pull on the connector housing—not the wires—when disconnecting it.
5. Secure the battery inside the enclosure with thin double-sided tape or another nonconductive mounting method.
6. Fasten the PCB to the enclosure with the included screws, with the touchscreen facing outward. Do not overtighten the threaded inserts.

![Kit enclosure assembly](https://github.com/justcallmekoko/ESP32Marauder/blob/master/pictures/IMG_3484%20-%20Copy.jpg?raw=true)

## Install Firmware

Use the [Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) and select **Marauder Kit**, or follow [Update Firmware](update-firmware) and choose the release asset ending in `_kit.bin`.

For a development build, follow [Installing Firmware From Source](installing-firmware-from-source) and select the kit hardware target.

After installation, start with the [Getting Started](getting-started) and [Applications](applications) pages.
