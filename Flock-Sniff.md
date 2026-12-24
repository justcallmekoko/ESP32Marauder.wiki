# Flock Sniff
Flock Sniff looks for Flock-related BLE manufacturer data, advertised names, service identifiers, and listed MAC manufacturer prefixes. A prefix match alone can count as a BLE candidate, so false positives are possible. It also hops Wi-Fi channels to check probe requests for a matching vendor prefix, wildcard SSID, and vendor signature, and saves a Flock PCAP. Wardrive uses the same Wi-Fi probe check. These are candidate detections, not proof that a particular device is a Flock camera. See [Flock Wardrive](flock-wardrive) for how observations appear in the wardrive dashboard.

> **Privacy:** Detected radio identifiers and proximity can reveal security-equipment locations. Censor affects supported display fields only and does not redact serial output or retained observations; a detection is not definitive device attribution. See [Privacy and Data Handling](privacy-and-data-handling).

## Menu Path
`Bluetooth`>`Sniffers`>`Flock Sniff`

## CLI
This function is available through the [Marauder CLI](cli). Stop Flock Sniff with [stopscan](stopscan).

`sniffbt -t flock`
