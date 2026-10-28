# Update Firmware Menu
<p align="left">
  <img alt="ESP32 WROOM-32U" src="https://github.com/justcallmekoko/ESP32Marauder/blob/master/pictures/icons/update_22.bmp?raw=true" width="100">
</p>

In v1.20, **Device > Update Firmware** opens the SD-card firmware picker on targets with supported SD storage. The CLI equivalent is `update -s`.

The legacy Web Update and ESP8266 Update choices are not exposed by the v1.20 menu. `update -w` is not implemented by the current CLI.

For a blank device, unknown partition layout, or target/layout change, use the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) for a complete target-specific installation. SD/application updates require an already compatible bootloader and partition table. See [Install or Update Firmware](update-firmware).
