# RF Log Lite

RF Log Lite is GOGUFW's purpose-built, low-memory history for completed analog radio activity. It is not the larger F4HWN RF Log implementation.

![RF Log Lite activity history](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/rf-log-lite.png)

## What it records

The latest **20 completed RX/TX events** are kept in RAM. Each row contains:

- `RX` or `TX`;
- the memory-channel name, or the frequency for a VFO event;
- duration in `MM:SS` format;
- age, such as `NOW`, minutes or hours.

Messenger/FSK packets are excluded. The history is cleared when the radio restarts, so RF Log Lite does not reserve external-flash storage or create flash wear.

## Open RF Log Lite

Use either method:

1. Briefly press **F**, hold **SIDE1** or **SIDE2**, select **RF LOG** in the Action Picker and press **MENU**.
2. Assign **RF LOG** directly to `F1Shrt`, `F1Long`, `F2Shrt`, `F2Long` or `M Long`, then use that key normally.

## Controls

| Key | Action |
| --- | --- |
| **UP/DOWN** | Move one event at a time through the history. |
| **MENU / SELECT** | Load the selected memory channel or VFO frequency into the currently active VFO and return to the main screen. |
| **EXIT** | Return without changing the active VFO. |

The top-right counter shows the selected entry and total number of stored events, for example `1/5` or `8/20`.

The screen follows the common GOGUFW layout: title and counter on the header row, four vertically centred entries between the dotted separators, and `SELECT` / `EXIT` controls in the footer.
