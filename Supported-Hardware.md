# Supported Hardware and Firmware Targets

This page is the firmware compatibility index. A target listed here receives a precompiled application binary from the release workflow. That does **not** mean every target is a JustCallMeKoko product. For shop products and product-specific support, see [Official Marauder Hardware](marauder-versions).

Always match the complete hardware name and binary suffix. Never substitute a binary merely because two devices use the same ESP32 family.

## Current Shop Hardware

| Hardware | Processor | Interface | Key hardware | Release binary |
| --- | --- | --- | --- | --- |
| Marauder v8 | ESP32-C5 | 2.8-inch touch UI + CLI | dual-band Wi-Fi, BLE, SD, GPS | `_v8.bin` |
| Marauder Mini v3 | ESP32-C5 | 128x128 display, 5-way control + CLI | dual-band Wi-Fi, BLE, SD, GPS | `_mini_v3.bin` |
| BFFB v2 | ESP32 | Flipper companion/CLI | SD and GPS; separate nRF24 and sub-GHz radios | `_marauder_dev_board_pro.bin` |

## Maintained Official and Legacy Hardware

| Hardware | Processor | Interface | Key hardware | Release binary |
| --- | --- | --- | --- | --- |
| Marauder v4 (OG) | ESP32 | 2.8-inch touch UI + CLI | SD; optional GPS | `_old_hardware.bin` |
| Marauder v6 | ESP32 | 2.8-inch touch UI + CLI | SD; battery; optional GPS | `_v6.bin` |
| Marauder v6.1/v6.2 | ESP32 | 2.8-inch touch UI + CLI | revised SD; v6.2 GPS | `_v6_1.bin` |
| Marauder Kit | ESP32 | Touch UI + CLI | user-supplied Huzzah32 and battery | `_kit.bin` |
| Marauder Mini | ESP32 | Compact display, 5-way control + CLI | SD, GPS, battery | `_mini.bin` |
| Marauder v7 | ESP32 | Display, 5-way control + CLI | SD, GPS, battery gauge | `_marauder_v7.bin` |
| Marauder Dev Board Pro | ESP32 | Flipper companion/CLI | SD; optional GPS expansion | `_marauder_dev_board_pro.bin` |

## Additional Maintained Product Variant

| Hardware | Processor | Interface | Key hardware | Release binary |
| --- | --- | --- | --- | --- |
| Dual Mini C5 | ESP32-C5 | 128x128 display, 5-way control + CLI | dual-band Wi-Fi, BLE, SD, GPS | `_dual_mini_c5.bin` |

## Other Precompiled Targets

| Hardware | Processor | Release binary |
| --- | --- | --- |
| Flipper Zero WiFi Dev Board | ESP32-S2 | `_flipper.bin` |
| Flipper Zero Multi Board S3 | ESP32-S3 | `_multiboardS3.bin` |
| ESP32 LDDB / compatible headless ESP32 | ESP32 | `_esp32_lddb.bin` |
| M5StickC Plus | ESP32 | `_m5stickc_plus.bin` |
| M5StickC Plus 2 | ESP32 | `_m5stickc_plus2.bin` |
| M5Stack Fire | ESP32 | `_m5stack_fire.bin` |
| M5Stack Core2 for AWS | ESP32 | `_m5stack_core2_aws.bin` |
| ESP32-S2 Reverse Feather | ESP32-S2 | `_rev_feather.bin` |
| CYD 2432S028 | ESP32 | `_cyd_2432S028.bin` |
| CYD 2432S024 GUITION | ESP32 | `_cyd_2432S024_guition.bin` |
| CYD 2432S028 2 USB | ESP32 | `_cyd_2432S028_2usb.bin` |
| CYD 3.5 inch | ESP32 | `_cyd_3_5_inch.bin` |
| M5 Cardputer | ESP32-S3 | `_m5cardputer.bin` |
| M5 Cardputer ADV | ESP32-S3 | `_m5cardputer_adv.bin` |
| ESP32-C5-DevKitC-1 | ESP32-C5 | `_esp32c5devkitc1.bin` |
| LilyGo T-Dongle C5 | ESP32-C5 | `_t_dongle_c5.bin` |
| M5 Nano C6 | ESP32-C6 | `_m5nanoc6.bin` |
| Marauder Pancake | ESP32-C5 | `_pancake.bin` |

## ESP32-C5 Flash Layouts

Marauder v8, Mini v3, Dual Mini C5, ESP32-C5-DevKitC-1, and Marauder Pancake use the 8 MB `default_8MB` layout. Application binaries begin at `0x10000`; a clean install must use the matching bootloader and partition table.

LilyGo T-Dongle C5 uses its own 16 MB layout with 3 MB OTA application slots. Do not use the 8 MB C5 partition table on that device.

Use the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) whenever possible so the target, chip, offsets, and partition files are selected together.

See [M5Stack Fire and Core2 for AWS](m5stack-fire-and-core2-for-aws) for controls, Faces keyboard behavior, GPS wiring, and flashing notes.

## Support Boundaries

- **Official product support:** hardware sold by JustCallMeKoko and documented under [Marauder Versions](marauder-versions).
- **Firmware target support:** precompiled binaries listed on this page.
- **Source compatibility:** other ESP32 boards may work after custom configuration, but are not interchangeable with a listed release target.
