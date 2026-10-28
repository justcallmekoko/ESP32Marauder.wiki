# Installing Firmware via OTA

> **Deprecated:** The standalone `MarauderOTA` sketch is a legacy installation method. It is not part of the v1.20 firmware menu, and the v1.20 CLI does not implement `update -w`.

Use the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) for a clean installation because it selects the target-specific chip, bootloader, partition table, OTA data, application, and offsets together. Use [SD Update](sd-update) only when the device already has a compatible layout and supported SD storage.

These legacy instructions are intentionally retired rather than extended to current targets. See [Install or Update Firmware](update-firmware).
