# list
Get full list of access points scanned with [scanap](scanap) or SSIDs added with [ssid](ssid). Access points showing `(selected)` will be used in any future attacks. See [select](select).

> **Privacy:** Lists can print uncensored SSIDs, device addresses, and captured identifiers to serial. Censor is display-only and does not redact CLI output. See [Privacy and Data Handling](privacy-and-data-handling).

## Usage
```listap -a/-s/-c/-t```

#### Arguments
| Argument | Required/Optional | Description |
| -------- | ----------------- | ----------- |
| `-a/-s/-c/-t` | Required | Specify list of access point, ssids, stations, or Airtags to display |
