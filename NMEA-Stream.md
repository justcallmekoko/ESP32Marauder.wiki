# NMEA Stream

### Menu Path

`GPS` > `NMEA Stream`

NMEA Stream displays and forwards the live NMEA sentences received from the attached GPS module. Use it to verify receiver output, troubleshoot a GPS installation, or feed standard GPS data to another serial-aware tool.

> **Privacy:** NMEA sentences may contain precise coordinates, time, speed, and altitude. Censor does not alter this display or serial stream. Do not expose a live NMEA feed or recording unless you intend to reveal that location data. See [Privacy and Data Handling](privacy-and-data-handling).

NMEA output is raw receiver data. A sentence being present does not necessarily mean the receiver has a valid position fix; check its fix/status fields or the Marauder satellite indicator.
