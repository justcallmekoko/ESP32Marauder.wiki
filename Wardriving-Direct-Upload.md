Direct Upload enables the user to upload previous wardriving sessions directly to WiGLE and/or WDGWars from a Marauder device.

> **Privacy:** Uploading sends uncensored identifiers and location data to the selected third-party service. Censor does not sanitize upload files. Verify the file, destination, and account before uploading, and protect API credential files. See [Privacy and Data Handling](privacy-and-data-handling).

To add your WDG and WiGLE credentials, create the following text files on the root of your SD card:

| File Name | Content |
| ----------- | --------- |
| `wigle_api_name.txt` | Wigle API Name |
| `wigle_api_token.txt` | Wigle API Token |
| `wdg_key.txt` | WDG API Key |

Copy and paste the specified content (and nothing else) into the respective txt file and save. Insert the SD card into your Marauder device and allow the device to boot. The credentials will be saved to the device and the files will automatically be removed from the SD card.

For internet access when uploading log files, use the `join` CLI command or `Join WiFi` menu option after completing an AP scan. Beginning with v1.17.0, Marauder can store up to five Wi-Fi profiles. It scans first, prioritizes a saved network that is currently visible, and falls back through other saved profiles when required. See [Join WiFi and Saved Profiles](join).

Upload responses are streamed through bounded buffers so large service responses do not need to live on the task stack. Keep the device powered and connected until the result is displayed; do not remove the SD card during an upload.
