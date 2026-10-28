# Evil Portal
The evilportal command spawns an access point and hosts a webserver. The webserver serves a web page with username and password forms. Once a client connects to the access points and attempts to access any web page, they will be redirected to the web page served by Marauder. Any credentials they enter in the username and password fields will be displayed in Serial, Screen, and logs. Evilportal can be stopped with [stopscan](https://github.com/justcallmekoko/ESP32Marauder/wiki/stopscan) (tapping the screen on TFT models).

> **Privacy:** Censor does not protect submitted credentials, portal logs, or serial output. Use only test credentials with explicit authorization. See [Privacy and Data Handling](privacy-and-data-handling).

The v1.20 display flow requires choosing one AP name, reviewing the scope, and selecting **Start Attack**. See [Evil Portal Workflow](evil-portal-workflow) and [evilportal](evilportal) for display and CLI usage.
