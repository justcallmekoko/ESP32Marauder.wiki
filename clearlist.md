# clearlist
Clears retained access points, user SSIDs, or stations collected with `sniffbeacon`, `scanall`, or [ssid](ssid).
It is important to note if the list of access points is cleared, the list of stations will be cleared as well.

## Usage
`clearlist -a/-s/-c`

#### Arguments
| Argument | Required/Optional | Description |
| -------- | ----------------- | ----------- |
| `-a/-s/-c` | Required | Specify list of access points, ssids, or stations to clear |

#### Examples
Clear list of scanned APs: `clearlist -a`
Clear list of SSIDs: `clearlist -s`
Clear list of stations: `clearlist -c`
