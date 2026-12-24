# v1.22.0 Changes

The v1.22.0 firmware is built from `master` commit [`5534e23`](https://github.com/justcallmekoko/ESP32Marauder/commit/5534e2385089e5bf5ff97da027ffb46882b4e613). The stable release is currently a **draft**; use the [releases page](https://github.com/justcallmekoko/ESP32Marauder/releases) to check publication status before installing it as a stable release.

## Field collection

- [Wardrive](wardrive) now adapts Wi-Fi channel dwell time to observed device counts, with periodic uniform passes to refresh the weights. Its larger-screen dashboard adds band and Bluetooth totals, Flock count, recent strong detections, a channel distribution graph, scan status, and an SD recording badge.
- [Wardriving Direct Upload](wardriving-direct-upload) has a clearer progress display, file counter for batches, and readable failure screens.
- [Wardrive Stats](wardrive-stats) caches WiGLE and WDGWars account stats in SPIFFS, refreshes after uploads, and can fetch through saved Wi-Fi.
- Flock Wi-Fi probe detection now requires more specific signature checks; BLE matching can still accept a listed manufacturer prefix alone. See [Flock Sniff](flock-sniff).

## Device and Bluetooth

- [Touch calibration](marauder-settings#touch-calibration) can be run from Device Settings on supported resistive-touch hardware. It saves values in NVS while retaining the built-in defaults as a fallback.
- [BLERP Check](blerp-check) adds an active BLE re-pairing diagnostic with device selection, sweep mode, serial commands, and on-screen results.
- Most Bluetooth-capable legacy targets were updated to the NimBLE 2 library used by Marauder v8 and Mini v3. Marauder v7.1 still uses the older library.

See the [full code comparison](https://github.com/justcallmekoko/ESP32Marauder/compare/v1.21.1...5534e2385089e5bf5ff97da027ffb46882b4e613) for the exact change history.
