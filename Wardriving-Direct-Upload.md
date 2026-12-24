# Wardriving Direct Upload

Direct Upload sends saved wardrive logs from the device's SD card to WiGLE, WDGWars, or both. Use **WiFi > General > Upload Wardrive Logs** to choose one log or **Upload All** for a batch. The serial command is `upload -d <wigle/wdg/both>`.

> **Privacy:** Uploading sends uncensored identifiers and location data to the selected service. Censor does not sanitize upload files. Review the file, destination, and account before uploading. See [Privacy and Data Handling](privacy-and-data-handling).

## Credentials and Wi-Fi

Create these plain-text files at the root of the SD card, with only the indicated value in each file:

| File | Value |
| --- | --- |
| `wigle_api_name.txt` | WiGLE API name |
| `wigle_api_token.txt` | WiGLE API token |
| `wdg_key.txt` | WDGWars API key |

Insert the card and boot Marauder. The firmware imports the credentials into device settings and removes the source files from the SD card. Protect both the original files and any backups of device settings.

Save a Wi-Fi profile using [Join WiFi](join) before using either the display or CLI upload flow. Marauder scans for available saved networks and tries the saved profiles as needed. Keep the device powered, Wi-Fi available, and SD card inserted until the result appears.

## Progress and results

The progress screen shows the destination, current file number out of the batch total, source filename, percentage, and whether the device is uploading or verifying the response. The bar and panels adapt to both compact and full-size displays.

An upload failure shows the service, filename, and reason on screen for at least five seconds. The batch summary shows sent and failed file counts. A successful service upload writes a `.wigle` or `.wdg` marker next to the log. The current upload paths do not use those markers to skip files, so selecting the same log again resends it. A marker-write failure is reported separately because the service may already have accepted the upload.

After a successful upload, Marauder requests updated [Wardrive Stats](wardrive-stats) from that service. For a batch, it refreshes once after the files finish. A stats refresh failure is shown separately from the upload result, and the last saved stats remain available. You can also fetch stats manually from the stats menu.

## Delete saved logs

**WiFi > General > Upload Wardrive Logs > Delete Wardrive Logs** asks for confirmation, then deletes all `wardrive_*` and `wigle-*` files on the SD card, including their `.wigle` and `.wdg` markers. This cannot be undone; copy any logs you want to keep before confirming.
