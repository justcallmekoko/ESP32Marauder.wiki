# Troubleshooting

Start with the exact board name in [Supported Hardware](supported-hardware). A firmware image for a similar looking board can have different display pins, flash layout, or peripherals.

## Black screen or no boot after flashing

Confirm the selected hardware target and follow [Update Firmware](update-firmware). If the partition layout is unknown or changed, perform a complete installation for that target before applying an application-only image. Check the serial output for the first boot error.

## Touch input is inaccurate

On supported resistive-touch ILI9341 hardware, use **Device > Settings > Calibrate Touch**. The saved values persist across reboots; see [Touch calibration](marauder-settings#touch-calibration). If the display or touch controller does not respond, verify the target and wiring first.

## Wardrive does not save observations

Check the [wardrive SD badge](wardrive#channel-schedule-and-display), **SavePCAP**, card insertion, FAT32 formatting, and GPS fix. An enabled geofence intentionally pauses scanning and logging inside its exclusion zone. The [FAQ](faq#my-sd-card-is-not-detected-by-the-marauder) covers card detection.

## Wardrive upload or stats fetch fails

Check that a [saved Wi-Fi profile](join) can connect, then confirm the correct platform credential or API key under [Wardriving Direct Upload](wardriving-direct-upload). The upload screen holds the platform, file, and failure reason so it can be read. [Wardrive Stats](wardrive-stats) explains fetch and cached-data behavior.

## More help

See the [FAQ](faq), [hardware guides](hardware), and [project issues](https://github.com/justcallmekoko/ESP32Marauder/issues). Include the hardware target, firmware version, action taken, and serial output when reporting a problem. Remove credentials and sensitive radio identifiers first.
