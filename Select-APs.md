# Select APs
<p align="left">
  <img alt="ESP32 WROOM-32U" src="https://github.com/justcallmekoko/ESP32Marauder/blob/master/pictures/icons/keyboard_22.bmp?raw=true" width="100">
</p>

### Menu Location
`WiFi`>`General`>`Select APs`

### Info
The ESP32 Marauder maintains a list of access points scanned with [Scan APs](scan-aps). If this option is selected, the full list of all access points scanned in the current session will be displayed on a scrollable list. To select access points for general or CLI-driven operations, traverse the list and toggle the desired entries. Selected access points are shown in the active selection color. The v1.20 display attack workflow also provides target pickers inside each attack and builds a separate reviewed per-AP plan. Selecting a station automatically selects its associated AP; deselecting that station does not automatically deselect the AP.

The list of access points can be cleared by using [Clear APs](clear-aps). Subsequent scans will append access points to the current list. If the user is actively changing physical locations while scanning, it is recommended the list be cleared with each scan to avoid hogging memory.