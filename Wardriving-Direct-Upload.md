Direct Upload enables the user to upload previous wardriving sessions directly to WiGLE and/or WDGWars from a Marauder device.

To add your WDG and WiGLE credentials, create the following text files on the root of your SD card:

| File Name | Content |
| ----------- | --------- |
| `wigle_api_name.txt` | Wigle API Name |
| `wigle_api_token.txt` | Wigle API Token |
| `wdg_key.txt` | WDG API Key |

Copy and paste the specified content (and nothing else) into the respective txt file and save. Insert the SD card into your Marauder device and allow the device to boot. The credentials will be saved to the device and the files will automatically be removed from the SD card.

For internet access when uploading your log files, use the `join` CLI command or `Join WiFi` menu option after completing an AP scan. Upon joining WiFi successfully, these WiFi credentials will be saved. Anytime you execute a direct upload to WDG or WiGLE, these credentials will automatically be used to attempt to connect to WiFi and perform the upload.