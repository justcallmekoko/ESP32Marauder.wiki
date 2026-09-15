# Flipper Zero WiFi Dev Board with Marauder

The Flipper Zero can control Marauder over UART through a compatible ESP32 expansion board. The ESP32 runs Marauder; the Flipper companion app provides the interface.

## Install the Companion App

Install the current [WiFi Marauder companion app](https://github.com/0xchocolate/flipperzero-wifi-marauder) through a compatible Flipper application catalog or build it for your installed Flipper firmware. Connect the ESP32 expansion board before launching the app.

Companion-app availability varies between Flipper firmware distributions. If an included build is outdated, install or build the current app rather than changing the ESP32 firmware to match an old menu.

## Install Marauder on the ESP32 Board

Use the [Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) and select **Flipper Zero WiFi Dev Board**, or follow [Update Firmware](update-firmware) and choose the release asset ending in `_flipper.bin`.

Use [Installing Firmware From Source](installing-firmware-from-source) only when developing or customizing the target.

## Optional microSD Modification

A microSD breakout allows PCAP and other supported logs to be stored by the ESP32. Wire only a 3.3 V-compatible breakout.

| microSD breakout | Flipper WiFi Dev Board |
| --- | --- |
| VCC | 3V3 |
| GND | GND |
| DI / MOSI | IO35 |
| DO / MISO | IO37 |
| SCK | IO36 |
| CS | IO10 |

Power off both devices before soldering. Verify for shorts and correct voltage before reconnecting the board.

## Troubleshooting

- Confirm the ESP32 board has the `_flipper.bin` target, not a display-target binary.
- Confirm the Flipper app and its resources were installed for the active Flipper firmware.
- Reseat the expansion board and restart both devices if the UART connection is not detected.
- See [CLI](cli) to test Marauder directly over USB serial and isolate a companion-app problem.
- Check [FAQ](faq) before opening an [issue](https://github.com/justcallmekoko/ESP32Marauder/issues).

After installation, continue with [Getting Started](getting-started), [Applications](applications), and [Workflow Examples](workflow-examples).
