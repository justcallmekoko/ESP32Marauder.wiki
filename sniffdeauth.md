# sniffdeauth

Sniff and display deauthentication frames on screen. While the `sniffdeauth` function is running, Marauder automatically cycles through channels to capture as much traffic as possible. This function can be stopped with [`stopscan`](stopscan). For more information on Deauthentication, see [Deauthentication Attack](https://en.wikipedia.org/wiki/Wi-Fi_deauthentication_attack)

> **Privacy:** Deauthentication frames contain source and destination device addresses and activity metadata. Censor does not redact serial output or saved captures. See [Privacy and Data Handling](privacy-and-data-handling).

## Usage
```sniffdeauth```
