# Update Firmware
# Don't buy fake hardware. It's a cash grab and it's trash. If it's not from [JustCallMeKoko LLC](https://justcallmekokollc.com), [AWOK Dynamics](https://awokdynamics.com), [RabbitLabs](https://rabbit-labs.com/), or DIY, don't expect much from your 3rd party vendor.
If I didn't list your store above and you believe I should, DM me. We'll chat.

## Flipper Zero WiFi Dev Board, ESP32 Wemos D1 Mini Adapter
You can use any of the following options to update your Flipper Zero WiFi Dev Board Marauder firmware:
  - [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) **(RECOMMENDED)**
  - [SD Card/CLI Update](https://github.com/justcallmekoko/ESP32Marauder/wiki/update) **(also recommended)**
  - [ESP Terminator](https://espterminator.com/) **(also recommended**)
  - [FZEE Flasher](https://fzeeflasher.github.io/)
  - [FZEasyMarauderFlash](https://github.com/SkeletonMan03/FZEasyMarauderFlash)
  - [Spacehuhn Web Updater](#using-spacehuhn-web-updater)

## ESP32 Marauder v4, v6, v7, Kit, Mini, WiFi Dev Board Pro:
You can use any of the following options to update your official ESP32 Marauder hardware:
  - [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) **(RECOMMENDED)**
  - [SD Card/CLI Update](https://github.com/justcallmekoko/ESP32Marauder/wiki/update) **(recommended)**
  - [ESP Terminator](https://espterminator.com/) **(also recommended**)
  - [FZEE Flasher](https://fzeeflasher.github.io/)
  - [Update Firmware Menu](update-firmware-menu)
  - [Spacehuhn Web Updater](#using-spacehuhn-web-updater)

## Using Spacehuhn Web Updater
You can use the web updater made by Spacehuhn to install/update the Marauder firmware on your device. To do so, you will need to provide the Marauder firmware file, partition file, and bootloader file to the installer. Please use the instructions and table below to update your device.

1. Go to the [Web Updater](https://esp.huhn.me/)
2. With your device plugged in, click connect
3. Use the following table to select the appropriate files and place them at the corresponding address
    - Enter the address shown as the blue text in the appropriate space and add the file linked to that blue text  

|            | ESP32 Marauder v4, v6, Kit, Mini, v7 | Flipper Zero WiFi Dev Board | Flipper Zero Multi Board S3 | WiFi Dev Board Pro/LDDB/NodeMCU-32S/ESP32 Wemos D1 Mini/BFFB |
| ---------- | -------------------------------- | --------------------------- | --------------------------- | ------------------ |
| Bootloader | [0x1000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/MarauderV4/esp32_marauder.ino.bootloader.bin) | [0x1000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroDevBoard/esp32_marauder.ino.bootloader.bin) | [0x0](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroMultiBoardS3/esp32_marauder.ino.bootloader.bin) | [0x1000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/MarauderV4/esp32_marauder.ino.bootloader.bin) | 
| Partitions | [0x8000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/MarauderV4/esp32_marauder.ino.partitions.bin) | [0x8000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroDevBoard/esp32_marauder.ino.partitions.bin) | [0x8000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroMultiBoardS3/esp32_marauder.ino.partitions.bin) | [0x8000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/MarauderV4/esp32_marauder.ino.partitions.bin) |
| Boot App   | [0xE000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroMultiBoardS3/boot_app0.bin) | [0xE000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroMultiBoardS3/boot_app0.bin) | [0xE000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroMultiBoardS3/boot_app0.bin) | [0xE000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroMultiBoardS3/boot_app0.bin) |
| Firmware   | [0x10000](https://github.com/justcallmekoko/ESP32Marauder/releases/latest) | [0x10000](https://github.com/justcallmekoko/ESP32Marauder/releases/latest) | [0x10000](https://github.com/justcallmekoko/ESP32Marauder/releases/latest) | [0x10000](https://github.com/justcallmekoko/ESP32Marauder/releases/latest) |

  - Use the following table to select the proper Marauder binary for your hardware. Please refer to version marking on your Marauder hardware is present.  

| Hardware | Binary Version |
| -------- | -------------- |
| v4 (OG) | `_old_hardware.bin` |
| v6 | `_new_hardware.bin`/`_v6.bin` |
| v6.1/v6.2 | `_v6_1.bin` |
| v7 | `_v7.bin` |
| v8 | `_v8.bin |
| Kit | `_kit.bin` |
| Mini | `_mini.bin` |
| Mini v3 (C5 Edition) | `_mini_v3.bin` |
| Flipper Zero | `_flipper.bin` |
| MutliBoard S3 | `_multiboardS3.bin` |
| LDDB/NodeMCU/Wemos | `_lddb.bin` |
| Dev Board Pro | `_marauder_dev_board_pro.bin` |
| BFFB | `_marauder_dev_board_pro.bin` |
| ESP32-S2 Reverse Feather | `_rev_feather.bin` |
| CYD 2432S028(R) | `_cyd_2432S028.bin` |
| RL Phantom | `_cyd_2432S024_guition.bin` |
| CYD 2432S028 2 USB | `_cyd_2432S028_2usb.bin` |
| M5 Cardputer | `_m5cardputer.bin` (Available on M5 Burner) |
| M5 Cardputer ADV | `_m5cardputer_adv.bin` |
| ESP32-C5 DevKit | [`_esp32c5_devkit.bin`](https://github.com/justcallmekoko/ESP32Marauder/wiki/ESP32%E2%80%90C5%E2%80%90DevKitC%E2%80%901) |
| AWOK V2/V3 screen (white usb) | `_v6_1.bin` |
| AWOK V2 flipper (orange usb) | `_flipper.bin` |
| AWOK V3 flipper (orange usb) | `_marauder_dev_board_pro.bin` |

4. Click program and wait. Once it says "To run the new firmware please reset your device", either hit the reset button or just flick the power switch off and back on