# Wardrive

Wardrive repeatedly scans Wi-Fi channels and records detected access points with GPS position to a `wardrive_` log on the SD card. BLE observations and matching Flock candidates can also be collected on Bluetooth-capable hardware. The scan requires a working GPS module; records are written only with a valid fix. An enabled geofence pauses scanning and logging while the device is inside its exclusion zone.

> **Privacy:** Wardrive files pair device identifiers with precise location data. Censor masks supported names in the on-screen latest-scan feed, but does not redact coordinates, SD logs, serial output, or uploads. Review files before sharing them. See [Privacy and Data Handling](privacy-and-data-handling).

## Menu and CLI

Open **WiFi > Sniffers > Wardrive**, or send `wardrive` through the [CLI](cli). Use `stopscan` or the normal display exit control to stop. The older `wardrive -s` and `wardrive -f` modes are not implemented by the current CLI. Flock candidates are collected in the normal wardrive when their radio signatures match; there is no separate Flock Wardrive menu. See [Flock Wardrive](flock-wardrive).

During an active wardrive, `wardrivepoi [label]` tags a GPS point of interest. Touch dashboards also provide a **POI (n)** control showing the current point count.

## Channel schedule and display

The scan prioritizes commonly used 2.4 GHz channels and, on dual-band hardware, common 5 GHz channels while still visiting the supported channel list. A channel starts at a 100 ms Wi-Fi scan dwell on dual-band hardware or 125 ms on 2.4 GHz-only hardware. Subsequent passes add 20 ms per device observed on that channel, capped at eight increments. Every fifth pass uses uniform dwell times to refresh channel popularity. The `ANALYZING` label marks a uniform pass; `WEIGHTS ON` marks a weighted pass. BLE scans are interleaved on Bluetooth-capable builds.

On full-size displays at least 240 × 320 pixels, the dashboard uses the firmware's menu font and dark panels for:

- Total Wi-Fi plus BLE observations and Flock candidate count
- Separate 2.4 GHz, 5 GHz, and Bluetooth counts; large counts are abbreviated (for example, `101.4K`)
- **Latest Scan**, with up to five recent strong detections. The small W/B/F marker is green for Wi-Fi, cyan for Bluetooth, or red for Flock; item text remains white. Displayed names follow the Censor setting.
- **Distribution Graph**, updated after a completed Wi-Fi channel pass to show observed devices per channel

Smaller displays use a compact text layout. The full-size screen also shows a wardrive SD badge: `SD REC` means storage logging is active, `SD WAIT` means the card is available but not recording yet, `SD OFF` means **SavePCAP** is disabled, `NO SD` means no usable card, and `SD ERR` means a storage error. The **GF: IN name** badge is red when an exclusion zone pauses the scan; **GF: CLEAR** is green outside enabled zones. A valid GPS fix is still required for a point to be written.

## Logs, uploads, and stats

Logs are saved to the onboard SD card, or to the Flipper SD card when the required serial firmware/storage arrangement is installed. WiGLE-format wardrive logs can be uploaded to [WiGLE](https://wigle.net/) or WDGWars through [Direct Upload](wardriving-direct-upload). [Wardrive Stats](wardrive-stats) shows cached platform totals and can fetch new values using saved Wi-Fi.

Before sharing a log, [Wardacted](wardacted) can remove selected locations or identifiers in your browser.

## Geofences

GPS/SD-capable targets can configure circular exclusion zones under **Device > Geofences**. While the device is inside any enabled zone, Wi-Fi/BLE scanning and logging pause; they resume outside it. Confirm the **GF** badge before collecting. GPS accuracy varies, so a geofence is not a precise physical boundary.

## Thanks

Thanks to [JosephHewitt](https://github.com/JosephHewitt/) for the [Wardriver](https://github.com/JosephHewitt/wardriver_rev3/tree/main) project that informed Marauder's original wardriving implementation.
