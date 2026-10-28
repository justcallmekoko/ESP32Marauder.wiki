# Device Info
<p align="left">
  <img alt="ESP32 WROOM-32U" src="https://github.com/justcallmekoko/ESP32Marauder/blob/master/pictures/icons/device_info_22.bmp?raw=true" width="100">
</p>

Device Info displays the firmware version, hardware name, fitted radio module's FCC ID, running application partition, ESP-IDF version, bypass state, and available interface MAC addresses. The no-argument serial `info` command reports the same device-level fields.

The FCC ID identifies the installed radio module; it is not a separate end-product approval. Supported WROOM-U builds report `2AC7Z-ESPC5WROOMU` or `2AC7Z-ESP32WROOM32U` as appropriate, Dev Board Pro/WROOM-32E reports `2AC7Z-ESP32WROOM32E`, and targets without an authoritative mapping report `See hardware label`.

The running OTA application partition is normally `app0` or `app1` and identifies which application slot booted.
