# Deauthentication Attack workflow

Use only on equipment and networks you own or are explicitly authorized to test.

## Display workflow (v1.20)

1. For station targeting, run **WiFi > Sniffers > Scan AP/STA** first.
2. Open **WiFi > Attacks > Deauth**.
3. Choose an AP.
4. Choose **Broadcast**, **All Stations**, or **Pick Stations**.
5. If using **Pick Stations**, select one or more stations associated with that AP, then choose **Review / Continue**.
6. On **Review Attack**, verify each AP and its mode/count.
7. Optionally choose **Add Another AP** and assign a different mode.
8. Choose **Start Attack** only after confirming the complete scope.

**All Stations** requires at least one discovered station for that AP. **Pick Stations** requires at least one selected station. Existing selected APs seed broadcast profiles when the Deauth workflow opens, but the review screen is authoritative.

## CLI broadcast workflow

1. Start AP collection with `sniffbeacon` and stop it with `stopscan`.
2. Run `list -a`.
3. Select targets with `select -a <indices>`.
4. Verify with `list -a`.
5. Run `attack -t deauth`.

## CLI station-targeted workflow

1. Run `scanall` so AP/station relationships are collected, then `stopscan`.
2. Review `list -a` and `list -c`.
3. Select stations with `select -c <indices>`. Selecting a station also selects its associated AP.
4. Recheck both lists.
5. Run `attack -t deauth -c`.

The CLI uses one global selected-list mode and does not support the display workflow's mixed per-AP profile plan.

## Manual CLI workflow

No scan is required:

`attack -t deauth -s 00:00:00:00:00:00 -d ff:ff:ff:ff:ff:ff`

### References

- [Scan AP/STA](scan-all)
- [list](list)
- [select](select)
- [attack](attack)
