# Flock observations during Wardrive

The current firmware does not expose a separate **Flock Wardrive** menu or `wardrive -f` command. Run the normal [Wardrive](wardrive) scan from **WiFi > Sniffers > Wardrive** or with `wardrive`. On hardware with Bluetooth, matching BLE observations can contribute to the Flock candidate count. Matching Wi-Fi probe requests can also be logged as Flock candidates with GPS data when a valid fix is available and the device is outside enabled geofence exclusion zones.

Flock classification is a radio-signature match, not proof that a particular camera is present. The current Wi-Fi probe path requires a matching manufacturer prefix, wildcard SSID, and vendor signature rather than accepting every probe from a matching prefix. See [Flock Sniff](flock-sniff) for the broader detector and [Privacy and Data Handling](privacy-and-data-handling) before sharing location-linked logs.
