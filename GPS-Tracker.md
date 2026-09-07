# GPS Tracker

### Menu Path
`GPS`>`GPS Tracker`

### Info
The GPS Tracker uses the attached GPS module to log location data and save it to a `.gpx` file on the SD card. The file can be imported into applications such as [GPX Studio](https://gpx.studio/app#0/0/0) to visualize the route on a map. For information on installing or using a GPS module, see [GPS Modification](gps-modification).

Beginning with v1.16.0, the tracker dashboard shows:

- GPS fix state and satellite count
- Elapsed tracking time
- Distance traveled and current speed
- Latitude and longitude
- Altitude and reported accuracy
- Number of points written to the GPX session
- GPX logging status on larger displays

The layout automatically adapts to compact and full-size Marauder screens. Session distance, elapsed time, speed, and point count are also printed through the CLI while tracking.

### Usage

1. Insert an SD card and wait for a valid GPS fix.
2. Navigate to `GPS`>`GPS Tracker`.
3. Leave the tracker running while moving along the desired route.
4. Exit the tracker normally to finish the GPX file before removing the SD card or powering the device off.
