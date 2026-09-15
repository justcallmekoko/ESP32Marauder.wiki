# Getting Started

## 1. Identify Your Hardware

Do not choose firmware by processor family alone. Find the exact device in [Supported Hardware and Firmware Targets](supported-hardware), then use the listed binary suffix. Closely related devices may use different displays, buttons, storage wiring, flash sizes, or partition layouts.

If you purchased official JustCallMeKoko hardware, start with its page under [Official Marauder Hardware](marauder-versions).

## 2. Install or Update Firmware

The [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) is the recommended installation path for supported hardware. See [Update Firmware](update-firmware) for alternatives, binary selection, C5 partition requirements, SD updates, and source builds.

When moving a device to a different partition layout, perform one complete installation with the correct bootloader and partition table before using application-only update files.

## 3. Learn the Interface

- Display-equipped hardware: [Menu Navigation](menu-navigation) and [Applications](applications)
- Headless or serial-controlled hardware: [Command Line Interface](cli)
- Flipper Zero expansion boards: [Flipper Zero Guide](flipper-zero)
- Device preferences: [Marauder Settings](marauder-settings)

## 4. Add Storage or GPS When Supported

An SD card enables PCAP capture, wardrive logs, Recon mission data, GPX tracks, SPIFFS backup/restore, SD firmware updates, and direct-upload workflows. GPS-enabled hardware can use [GPS Data](gps-data), [GPS Tracker](gps-tracker), wardriving, POI logging, and geofences. See [GPS Modification](gps-modification) for supported external wiring.

## 5. Choose a Workflow

- Survey and preserve Wi-Fi/BLE observations: [Recon](recon)
- Capture packets for later analysis: [Wi-Fi Sniffers](wifi-sniffers)
- Map access points or stations: [Wardrive](wardrive)
- Locate a transmitter by signal strength: [Fox Hunt](fox-hunt)
- Track a route independently of radio observations: [GPS Tracker](gps-tracker)
- Operate from scripts or a companion device: [CLI](cli)

## Before You Ask for Help

Record the hardware name, selected binary suffix, installed firmware version, installation method, serial output, and exact behavior. Then check [FAQ](faq) and [Troubleshooting](troubleshooting).
