# M5Stack Core2 for AWS

ESP32 Marauder provides a dedicated firmware target for the **M5Stack Core2 for AWS** (`_m5stack_core2_aws.bin`). It supports the 320x240 display, built-in microSD slot, battery reporting, brightness control, GPS, the three lower capacitive controls, and the optional M5Stack Faces keyboard.

## Controls

During normal use, the visible LCD surface is not an input. The three capacitive zones below the LCD are Up, Select/Exit, and Down.

Connect the Faces base through the M-Bus before boot. Marauder probes I2C address `0x08` at startup. If detected:

- `k` is Up and `m` is Down.
- `n` is Left/Back and `s` is Right/Select.
- Return selects menu entries, submits text, and exits active functions.
- Text fields use the Faces keyboard directly.

Without Faces, text fields temporarily enable the on-screen touch keyboard. Normal menus and functions continue to use only the three lower capacitive controls.

## GPS wiring

The pin names below are from the Marauder device's perspective.

| GPS | Core2 Port C |
| --- | --- |
| GPS TX | GPIO13 (Marauder RX) |
| GPS RX | GPIO14 (Marauder TX) |
| 5V | 5V |
| GND | GND |

The default GPS baud rate is 9600.

## Flashing

Use Marauder Installer and choose **M5Stack Core2 for AWS**. This target uses the board's 16 MB default partition layout. A standalone application image is flashed at `0x10000` only when that layout is already installed. For a clean or unknown device, use the complete installer image set rather than flashing only the application binary.
