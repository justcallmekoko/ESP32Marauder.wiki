# Bad Msg

Bad Msg crafts Message 1 of the 4-Way Handshake with the Install bit set and an all-zero MIC. Affected clients may reject the malformed frame and drop the connection. See the linked [research](https://papers.mathyvanhoef.com/wisec2022.pdf) for technical details.

## Display workflow

Open **WiFi > Attacks > Bad Msg**. For each AP, choose:

- **All Stations** — every discovered station associated with that AP
- **Pick Stations** — only selected stations associated with that AP

Different APs can use different modes in one plan. **All Stations** requires discovered stations; **Pick Stations** requires at least one selected station. Verify the complete scope on **Review Attack** before choosing **Start Attack**. Frames are station-addressed; this attack has no broadcast profile.

Run [Scan AP/STA](scan-all) before building station profiles.

## CLI Usage

`attack -t badmsg [-c]`

| Argument | Description |
| --- | --- |
| no `-c` | Target all discovered stations associated with selected APs |
| `-c` | Target selected stations across all retained AP/station relationships; AP selection is not required for this mode |

The CLI does not support mixed per-AP profile modes.
