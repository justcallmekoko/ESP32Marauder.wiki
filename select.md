# select
Select or deselect access points, user SSIDs, and stations for compatible CLI operations. The v1.20 display attack workflow builds and reviews its own per-AP plan. You must provide a comma separated list of indices of the desired access points and/or stations from [list](list).
Any specified indices that were not selected become selected; selected indices are toggled off. Selecting a station with `-c` also selects its associated AP when that relationship is known. Deselecting the station does not deselect the AP.

## Usage
```select [-a <CSL of target indices>] | [-s <CSL of target indices>] | [-c <CSL of target indices>]```

#### Arguments
| Argument | Required/Optional | Description |
| -------- | ----------------- | ----------- |
| `-a <CSL of target indices>/all` | Optional | The index numbers of the access points shown with [list](list) |
| `-s <CSL of target indices>` | Optional | The index numbers of the ssids shown with [list](list) |
| `-c <CSL of target indices>` | Optional | The index numbers of the stations show with [list](list) |
| `-f equals/contains <String>` | Optional | Select indices equal to or containing the specified string |

#### Examples
`select -a 1,3,5`: Selects APs at indices 1, 3, and 5
`select -a all`: Selects all APs in the list
`select -c 3,4,29`: Select stations at indices 3, 4, and 29
`select -a -f "equals 'E CORP' or contains EVIL"`: Select all APs who's ESSIDs are equal to `E COPR` or contain `EVIL`

