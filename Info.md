# Info
The `info` command displays firmware version, hardware name, fitted radio module FCC ID, running application partition, ESP-IDF version, bypass state, and interface MAC addresses. With `-a`, it displays retained scan data for one access point.

> **Privacy:** Access-point details may include uncensored SSIDs, MAC/BSSID values, and channel/security metadata in serial output. Censor is display-only. See [Privacy and Data Handling](privacy-and-data-handling).

## Usage
`info [-a <index>]`

#### Arguments
| Argument | Required/Optional | Description |
| -------- | ----------------- | ----------- |
| `no args` |                   | Display device information |
| `-a <index>` | Optional | Display [access point info](https://github.com/justcallmekoko/ESP32Marauder/wiki/view-ap-info) for AP at index |
