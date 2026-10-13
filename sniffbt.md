# sniffbt
Start anyone of the different types of Bluetooth sniffing. Using different switch arguments, you can specify filters to use while sniffing. If you do not specify a filter, it will default to sniffing all Bluetooth devices.

> **Privacy:** Bluetooth output can expose device names, addresses, advertisement data, and proximity. Censor does not redact CLI output or saved observations. See [Privacy and Data Handling](privacy-and-data-handling).

## Usage
`sniffbt [-t] <airtag/flipper/flock/meta>`

#### Arguments
| Argument | Required/Optional | Description |
| -------- | ----------------- | ----------- |
| `-t` | Optional| Specify sniffing for [Airtags](airtag-sniff), [Flipper Zero](flipper-sniff), [Flock](flock-sniff), or [Meta](meta-detect) |
