# Deauth

### Menu Location

**WiFi > Attacks > Deauth**

v1.20 uses a guided per-AP plan instead of immediately starting from one global selection list. Choose an AP, then choose its target mode:

- **Broadcast** — send broadcast deauthentication frames for that AP.
- **All Stations** — target every station discovered for that AP.
- **Pick Stations** — target only selected discovered stations for that AP.

Use **Add Another AP** to build a mixed plan—for example, broadcast on one AP and select individual stations on another. **All Stations** is valid only when the AP has discovered stations; **Pick Stations** requires at least one station selection. Review the complete plan and choose **Start Attack**.

Run **WiFi > Sniffers > Scan AP/STA** first when using station modes. The attack can be ended with the target's normal scan-exit control.

The more APs included, the less airtime each receives.

## CLI

The CLI retains the legacy list model:

- `attack -t deauth` — selected APs, broadcast destination
- `attack -t deauth -c` — selected stations associated with selected APs
- `attack -t deauth -s <source> -d <destination>` — manual addresses

See [Deauthentication Attack Workflow](deauthentication-attack-workflow).
