# M5Stack Fire and Core2 for AWS

ESP32 Marauder provides separate firmware targets for the **M5Stack Fire** and **M5Stack Core2 for AWS**. Select the exact device in Marauder Installer; the binaries are not interchangeable.

| Device | Binary suffix | Display and controls |
| --- | --- | --- |
| M5Stack Fire | `_m5stack_fire.bin` | 320x240 display; front A/B/C buttons are Up/Select/Down |
| M5Stack Core2 for AWS | `_m5stack_core2_aws.bin` | 320x240 touch display; lower A/B/C touch zones are Up/Select/Down |

Both targets support the built-in microSD slot, battery reporting, brightness control, GPS, and an optional M5Stack Faces keyboard.

## Faces keyboard

Connect the Faces base through the M-Bus before boot. Marauder probes I2C address `0x08` at startup:

- If detected, the keyboard supports text entry and menu control. Use W/S or `;`/`.` for Up/Down, Enter or `(` to select, A/D or `,`/`/` for Left/Right, and Backspace or `` ` `` to go back.
- If it is absent, the three front controls remain the default input method.

The original Faces keyboard and Keyboard3 normal character mode use the same address and byte-oriented input path.

## GPS wiring

The pin names below are from the Marauder device's perspective.

### Fire: M5GO Port B

Do not use the classic stackable GPS module's GPIO16/GPIO17 UART connection on a Fire with PSRAM; those pins are reserved by PSRAM. Use Port B with a UART adapter:

| GPS | Fire Port B |
| --- | --- |
| GPS TX | GPIO36 (Marauder RX) |
| GPS RX | GPIO26 (Marauder TX) |
| 5V | 5V |
| GND | GND |

GPIO36 is input-only, which is appropriate for receiving GPS data.

### Core2 for AWS: Port C

| GPS | Core2 Port C |
| --- | --- |
| GPS TX | GPIO13 (Marauder RX) |
| GPS RX | GPIO14 (Marauder TX) |
| 5V | 5V |
| GND | GND |

The default GPS baud rate is 9600.

## Flashing

Use Marauder Installer and choose **M5Stack Fire** or **M5Stack Core2 for AWS**. These targets use the boards' 16 MB default partition layout. A standalone application image is flashed at `0x10000` only when that layout is already installed. For a clean or unknown device, use the complete installer image set rather than flashing only the application binary.
