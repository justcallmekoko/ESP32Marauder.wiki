# Marauder Versions
There are several different versions of Marauder I have developed. Each Marauder has its own range of capabilities, some better than others. The following list describes each official version of the ESP32 Marauder.  

For firmware changes currently planned for the next release, see [v1.16.0 Changes](version-1.16.0).

- [ESP32 Marauder v4](marauder-v4)
- [ESP32 Marauder v6](marauder-v6)
- [ESP32 Marauder Mini](#esp32-marauder-mini)
- [ESP32 Marauder v7](marauder-v7)
- [ESP32 Marauder v8](marauder-v8)
- [ESP32 LDDB](#esp32-lddb)
- [Dev Board Pro](marauder-dev-board-pro)
- [Flipper Zero BFFB](bffb)

## Big Table of Features and stuff
|                | v4 (OG)            | v6                 | v6.1               | Kit                | Mini               | Flipper                                | v7                 | C5 Adapter                 |
| -------------- | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | -------------------------------------- | ------------------ | -------------------------- |
| Display        | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:                                    | :heavy_check_mark: | :x:                        |
| Touch          | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:                | :x:                                    | :x:                | :x:                        |
| Tactile Switch | :x:                | :x:                | :x:                | :x:                | :heavy_check_mark: | :x:                                    | :heavy_check_mark: | :x:                        |
| SD Card        | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:(with mod)           | :heavy_check_mark: | :heavy_check_mark:         |
| Battery        | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:(with flipper)       | :heavy_check_mark: | :heavy_check_mark:(flipper)|
| WiFi           | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:                     | :heavy_check_mark: | :heavy_check_mark:         |
| Bluetooth      | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:                                    | :heavy_check_mark: | :heavy_check_mark:         |
| Command Line   | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:                     | :heavy_check_mark: | :heavy_check_mark:         |
| Packet Monitor | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:                | :x:                                    | :x:                | :x:                        |
| Onscreen Keybd | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:                | :x:                                    | :x:                | :x:                        |
| Joystick Keybd | :x:                | :x:                | :x:                | :x:                | :heavy_check_mark: | :x:                                    | :heavy_check_mark: | :x:                        |
| PMKID Capture  | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:                     | :heavy_check_mark: | :heavy_check_mark:         |
| Deauth         | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:                     | :heavy_check_mark: | :heavy_check_mark:         |
| Raw Capture    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:                     | :heavy_check_mark: | :heavy_check_mark:         |
| AP Select      | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:                     | :heavy_check_mark: | :heavy_check_mark:         |
| Manual SSID    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:(CLI Only)           | :heavy_check_mark: | :heavy_check_mark:(CLI)    |
| SD Update      | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:(with mod)           | :heavy_check_mark: | :heavy_check_mark:         |
| Status LED     | :x:                | :x:                | :x:                | :x:                | :x:                | :heavy_check_mark:                     | :x:                | :heavy_check_mark:         |
| HID attacks    | :x:                | :x:                | :x:                | :x:                | :x:                | :x:                                    | :x:                | :x:                        |
| ESP8266 co-mcu | :x:                | :x:                | :x:                | :x:                | :x:                | :x:                                    | :x:                | :x:                        |
| Onboard GPS    | :x:                | :x:                | :heavy_check_mark: | :x:                | :heavy_check_mark: | :x:                                    | :heavy_check_mark: | :heavy_check_mark:         |
| Battery Monitor| :heavy_check_mark: (with mod)| :heavy_check_mark: (with mod)| :heavy_check_mark: (with mod)| :heavy_check_mark: (with mod)| :heavy_check_mark: (with mod)| :x: | :heavy_check_mark: |



## ESP32 Marauder Mini
The ESP32 Marauder Mini is an official discrete-sized Marauder end-user device, enabled with a 5-way tactile switch. It features on-board GPS, LiPo battery management, and an external 2.4ghz antenna with the option to mount an external GPS antenna as a replacement for the included patch antenna. The Mini has a 1.44" ST7735 screen and a 5-way tactile switch, enabling the user to navigate the various functions with a joystick. The Mini is fully controllable over Serial via the Marauder CLI.

### Modifications


#### Battery Fuel Gauge


## ESP32 LDDB
