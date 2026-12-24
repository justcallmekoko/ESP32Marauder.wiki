# Wardrive Stats

Wardrive Stats shows saved WiGLE and WDGWars account totals on supported direct-upload builds. The device keeps the last successful response in `/wardrive_platform_stats.json` in SPIFFS, so the page can be viewed without a network connection. A successful upload requests a stats refresh for the destination; a batch refresh runs after the batch completes. If that request fails, the upload result and last saved stats remain separate.

## Display menu

Open **WiFi > General > Wardrive Stats**, or **WiFi > General > Upload Wardrive Logs > Wardrive Stats**. Select **WiGLE Stats** or **WDG Wars Stats** to view the saved values. **Fetch Stats** connects using saved Wi-Fi profiles and refreshes both services. Each detail page also has **Fetch stats** for that service.

Set up the service API credentials as described in [Wardriving Direct Upload](wardriving-direct-upload), and save a Wi-Fi profile with [Join WiFi](join) before fetching. The device uses the same saved-network connection workflow as uploads. A failed fetch displays an error and does not replace the last successful snapshot.

WiGLE can show Wi-Fi GPS discoveries, world/month rank, Bluetooth and cell totals, sightings, and other values returned by the service. Its growth value appears only when there are enough saved daily samples; the label gives the actual period. WDGWars shows the fields its API actually returns, such as total found, Wi-Fi, BLE, aircraft, mesh, and gang. World rank, badges, new discoveries in the last 24 hours, and the 24-hour cap appear only when the response includes verified profile fields. Unavailable fields are omitted. WDGWars does not provide a firmware “level” stat.

## Serial CLI

```text
wardrivestats -d wigle
wardrivestats -d wdg
wardrivestats -d both
```

`-d` defaults to `both`. The CLI fetches and saves the selected service stats, then prints success or an error. It requires saved Wi-Fi and the corresponding API credentials. See [Privacy and Data Handling](privacy-and-data-handling) before sharing account information or logs.
