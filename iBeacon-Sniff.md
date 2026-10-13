# iBeacon Sniff

### Menu Paths

`Bluetooth` > `Bluetooth Sniffers` > `iBeacon Sniff`
`Bluetooth` > `Bluetooth Sniffers` > `iBeacon Info`

### Info

iBeacon Sniff passively detects Bluetooth Low Energy advertisements using Apple's iBeacon manufacturer-data format. Each retained device includes its Bluetooth MAC address, proximity UUID, major value, minor value, calibrated transmit power, current RSSI, and last-seen time.

> **Privacy:** iBeacon records contain addresses and deployment identifiers that may be location-linked. Censor masks supported display fields only; UUIDs, serial output, Recon logs, and other saved data remain uncensored. See [Privacy and Data Handling](privacy-and-data-handling).

Run `iBeacon Sniff` first to populate the list. Open `iBeacon Info` and select a detected beacon to view its information card. Long UUIDs are split across rows and the card can be scrolled on compact displays.

The scanner deduplicates advertisements by iBeacon identity (UUID, major, and minor) rather than by the advertiser's current BLE address. This keeps beacons that rotate their BLE address in one retained entry. Display updates are rate-limited so dense advertisement traffic does not make the interface unresponsive.

From the command line, use:

```text
sniffbt -t ibeacon
```

iBeacon detection is passive. Major and minor values are identifiers chosen by the beacon operator; they do not identify a person or prove ownership.

### Fox Hunt

After detecting an iBeacon, open `Bluetooth` > `Bluetooth Sniffers` > `Fox Hunt` > `iBeacons`. Select a beacon to monitor its live RSSI as a relative proximity aid.

### Recon

BLE Recon recognizes iBeacon advertisements during its normal scan. New iBeacons are retained in the BLE list, recorded in `obs.rlog` with observation type `i`, and counted in the mission manifest's `ibeacon` field. Repeat observations use type `I`.
