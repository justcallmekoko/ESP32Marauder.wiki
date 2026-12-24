# BLERP Check

BLERP Check is an active Bluetooth LE re-pairing security check for devices you own or are authorized to test. Marauder connects as an unfamiliar client, requests security, and observes the response. It is a diagnostic proof of concept; its result does not establish that user data was read or that every pairing path is vulnerable.

## Display menu

Open **Bluetooth > Attacks > BLERP Check**. Run a Bluetooth sniff first to populate the retained device list. **Sweep All Devices** checks that saved list (up to 250 entries); it ends immediately if the list is empty. You can also select one retained device. **Refresh** reloads the list. The check shows its progress and findings on screen; use the normal scan exit control to stop it.

## Serial CLI

```text
blerp
blerp -s
blerp -t <index>
```

`blerp` scans for connectable targets and checks them. `-s` sweeps the retained BLE device list; `-t` checks one entry from that list. Run `sniffbt` first for `-s` or `-t`. Use `stopscan` to stop an active check.

Results use four labels: **RED** means unauthenticated encryption was established with the unfamiliar client; **AMBER** means pairing completed with authentication; **GREEN** means the observed attempt did not establish unauthenticated re-pairing; **SKIP** means the target could not be evaluated, such as a failed or timed-out connection. A GREEN result describes this attempt only. Inspect the on-screen reason and serial `BLERP` lines before drawing conclusions.
