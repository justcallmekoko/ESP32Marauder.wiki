# Signal Monitor workflow

The v1.20 CLI uses `foxhunt` for live signal following; the old `sigmon` command is not present.

1. Collect APs with `sniffbeacon` or collect AP/station relationships with `scanall`.
2. Stop collection with `stopscan`.
3. Review target indices with `list -a` or `list -c`.
4. Start Fox Hunt for the desired target, for example:
   - AP: `foxhunt -w <ap index>`
   - Station: `foxhunt -s <ap index> <station index>`

See [Fox Hunt](fox-hunt) for all supported Wi-Fi and Bluetooth target types.
