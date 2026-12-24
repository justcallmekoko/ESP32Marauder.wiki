# Frequently Asked Questions

- [What is Marauder](#what-is-marauder)
- [Can I buy a Marauder](#can-i-buy-a-marauder)
- [Can I build my own Marauder](#can-i-build-my-own-marauder)
- [I bought a Marauder and the screen is just black when I turn it on](#i-bought-a-marauder-and-the-screen-is-just-black-when-i-turn-it-on)
- [class TFT_eSPI has no member named setTouch or getTouch](#class-tft_espi-has-no-member-named-settouch-or-gettouch)
- [How do I attach the screen to the ESP32](#how-do-i-attach-the-screen-to-the-esp32)
- [How do I attach the SD card reader to the ESP32](#how-do-i-attach-the-screen-to-the-esp32)
- [Does the Marauder firmware work on other ESP32 devices](#does-the-marauder-firmware-work-on-other-esp32-devices)
- [I updated the Marauder and now the touch screen does not work](#i-updated-the-marauder-and-now-the-touch-screen-does-not-work)
- [My SD card is not detected by the Marauder](#my-sd-card-is-not-detected-by-the-marauder)
- [Multiple Definition of `ieee80211_raw_frame_sanity_check`](#multiple-definition-of-ieee80211_raw_frame_sanity_check)
- [I tried to compile the firmware and it complained about LVGL](#i-tried-to-compile-the-firmware-and-it-complained-about-lvgl)
- [I can't connect to MarauderOTA when doing the MarauderOTA installation method](#i-cant-connect-to-marauderota-when-doing-the-marauderota-installation-method)
- [My Flipper dev board reverts back to MarauderOTA after I disconnect it from power](#my-flipper-dev-board-reverts-back-to-marauderota-after-i-disconnect-it-from-power)
- [How do I use different attacks and scans on commandline](#how-do-i-use-different-attacks-and-scans-on-commandline)
- [My PCAPs aren't saving](#my-pcaps-arent-saving)
- [Compilation error: 'class LinkedList<AccessPoint>' has no member named 'size'](#compilation-error-class-linkedlist-has-no-member-named-size)

## What is Marauder
The ESP32 Marauder is a WiFi and Bluetooth analysis tool. It hosts a suite of capabilities for frame capture, device enumeration, and frame transmission. It is intended to serve as a portable device to stand in for physically larger traffic capturing tools and to provide captured data for post-op analysis.

## Can I buy a Marauder
Yes. We offer official hardware with the firmware preloaded at our [shop](https://www.justcallmekokollc.com)

## Can I build my own Marauder
Yes. Start with a target listed under [Supported Hardware](supported-hardware) and follow its exact wiring, display, flash-layout, and build configuration. ESP32-family boards and displays are not interchangeable merely because the processor family matches.

## I bought a Marauder and the screen is just black when I turn it on
A black screen can result from the wrong hardware target, an incompatible flash layout, a display or power problem, or a boot failure. Confirm the exact target and follow [Update Firmware](update-firmware). For more checks, see [Troubleshooting](troubleshooting#black-screen-or-no-boot-after-flashing).

## class TFT_eSPI has no member named setTouch or getTouch
If you are building the project from source, follow [Installing Firmware From Source](installing-firmware-from-source). This error usually means the TFT_eSPI `User_Setup.h` has not been configured for the selected hardware target.

## How do I attach the screen to the ESP32
Refer to the wiring documentation shown in [IC Connections](https://github.com/justcallmekoko/ESP32Marauder/wiki/ic-connections#ili9341-tft-touch-screen)

## How do I attach the SD card reader to the ESP32
Refer to the wiring documentation shown in [IC Connections](https://github.com/justcallmekoko/ESP32Marauder/wiki/ic-connections#ili9341-tft-touch-screen)

## Does the Marauder firmware work on other ESP32 devices
Use [Supported Hardware](supported-hardware) for maintained precompiled targets. Other ESP32-family boards may require a custom board configuration, display driver, pins, partition layout, and source build; do not flash a listed binary solely because the chip family appears compatible.

## I updated the Marauder and now the touch screen does not work
A blank or inverted display after an update can indicate the wrong target binary or an incompatible partition/layout transition. Match the complete hardware name and release suffix in [Supported Hardware](supported-hardware), then follow [Update Firmware](update-firmware). If the display works but touch coordinates are inaccurate, try [Touch calibration](marauder-settings#touch-calibration) on supported resistive-touch hardware.

## My SD card is not detected by the Marauder
Ensure the size of the SD card you are using is less than or equal to 32GB. If this is the case, try using an SD card by Sandisk. Some other brands of SD card such as Samsung cause the Marauder not to boot properly or not initialize the SD card. You will also want to make sure the SD card is initialized in Fat32. If you are running any version of Marauder earlier than v0.9.15, update to the latest firmware.

## Multiple Definition of `ieee80211_raw_frame_sanity_check`
Make sure you followed [these steps](https://github.com/justcallmekoko/ESP32Marauder/wiki/arduino-ide-setup#these-next-steps-only-apply-if-you-plan-to-build-the-full-esp32-marauder-firmware-from-source) when setting up your Arduino IDE

## I tried to compile the firmware and it complained about LVGL
Make sure you have installed [`lv-arduino`](https://github.com/lvgl/lv_arduino) and not [`lvgl`](https://github.com/lvgl/lvgl) in your Arduino IDE

## I can't connect to MarauderOTA when doing the MarauderOTA installation method
MarauderOTA is a deprecated standalone installation method and is not exposed by v1.20 firmware. Use the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) or another current path under [Update Firmware](update-firmware).

## My Flipper dev board reverts back to MarauderOTA after I disconnect it from power
MarauderOTA is deprecated. Reinstall the exact Flipper target with the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) or a currently supported method under [Update Firmware](update-firmware).

## How do I use different attacks and scans on commandline
Check out some of the workflow examples [here](https://github.com/justcallmekoko/ESP32Marauder/wiki/workflow-examples)

## My PCAPs aren't saving
Make sure you have followed [these instructions](https://github.com/justcallmekoko/ESP32Marauder/wiki/flipper-zero#sd-card-modification) for installing the SD card modification on your flipper zero wifi dev board. PCAPs cannot save to the SD card connected to the actual Flipper Zero unless these three conditions are met:

- You are using the `flipper_sd_serial.bin`
- You are using a WiFi Dev Board that has an ESP32-S2 with supported connections
- You have enabled the SD Serial option in the Marauder companion app on your Flipper Zero

If these conditions have not been met, it is assumed you are using an SD card modification on your Dev Board or it came with an SD card slot.  
If you have already followed those instructions and you are certain you have followed them correctly, make sure you have the `SavePCAP` settings enabled. More information for settings can be found [here](marauder-settings). If that settings is enabled, try running [`settings -r`](https://github.com/justcallmekoko/ESP32Marauder/wiki/settings-cmd) to reset your settings.

## Compilation error: 'class LinkedList<AccessPoint>' has no member named 'size'
Go back and install the correct version of ESPAsyncWebServer I have listed [here](https://github.com/justcallmekoko/ESP32Marauder/wiki/installing-firmware-from-source)
