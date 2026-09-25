# GOGUFW for Quansheng UV-K1 / UV-K5 V3

## Overview

GOGUFW is a custom firmware for the Quansheng UV-K1 / UV-K5 V3 based on the F4HWN Fusion firmware.

The project focuses on practical radio-to-radio communication features while preserving the stability and usability of the original F4HWN platform.

Current stable release: **[GOGUFW 2.3.0](https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/releases/tag/v2.3.0)**.

Download `f4hwn.gogufw.v2.3.0.bin` and the matching `Gogufw_2.3.0_chirp_module.py` from that release. This firmware is for **UV-K1 / UV-K5 V3**, not UV-K5 V1/V2. GOGUFW Lite is a separate firmware for UV-K5 V1.

## Quick shortcuts

| Function | How to open |
| --- | --- |
| Messenger | **F + MENU** |
| HEARD / Range Check | **F + 7**, then **MENU** to send a PING |
| Search Frequency / Tone | **F + 4** / **F + STAR** |
| Spectrum | **F + 5** |
| CALLTX | **F + 9** |
| Backlight override | **F + 8**: always on → always off → normal strategy |
| Action Picker | Press **F**, then hold **SIDE1** or **SIDE2** |
| RF Log Lite | Select **RF LOG** in the Action Picker or assign it to a side key |
| Keypad lock | Hold **F** |
| Survival Mode | Hold **PTT + MENU while powering on** (default SetKey) |
| Multiboot selector | Hold **MENU while powering on**, without PTT |

## Survival Mode

A simplified session for basic voice communication, designed to reduce distractions and help conserve battery. Messenger/FSK, HEARD/Range Check, scanning, FM radio and Spectrum are unavailable; Dual Watch, cross-band operation and VOX are disabled for the session. The menu shows only the first 17 basic radio items.

Hold **PTT + the key selected in SetKey while powering on**. The default is **MENU**. Restart normally to leave Survival Mode. Entering the mode does not save its temporary overrides to EEPROM.

See [[Survival Mode]] for the full instructions and the distinction from normal **BatSav**.

## Memory Spectrum

Press **F + 5** from **MR** to scan stored channels, or from **VFO** to scan a frequency range. Memory Spectrum emphasizes channel names and uses manual operation.

Press **PTT once** to listen to a peak. Press **PTT again** in the peak view to open the stored channel (MR) or transfer the frequency to the active VFO, without transmitting. The radio returns to the main screen.

![Memory Spectrum](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/spectrum.png)

## Multiboot

GOGUFW supports the official F4HWN 6.0.0 multiboot format and can run as Main or in a compatible slot. Hold **MENU at power-on without PTT** to open the selector. UV Studio can manage firmware slots.

Each slot uses its own settings bank by default. **SetCfg** can select a compatible bank; normal restarts retain that selection, while returning from another firmware restores the slot's own bank. Calibration and the boot logo remain shared. Back up the radio before first using multiboot, and do not interrupt `Init Main`.

![Multiboot SetCfg screen](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/multiboot-setcfg.png)

---

# Main Features

## Messenger

Messenger is the flagship feature of GOGUFW.

It allows text messaging between supported GOGUFW radios using the built-in FSK modem, including compatible UV-K5 V1 radios running GOGUFW Lite.

### Features

- Inbox
- Sent Messages
- Drafts
- Message Notifications
- ACK Confirmation
- Automatic Retry
- Delivery Status Indicators
- Persistent Storage
- Duplicate Message Protection

### Delivery Status

| Symbol | Meaning |
|----------|----------|
| ? | Waiting for ACK |
| + | ACK received |
| x | Delivery failed |

Inbox and Sent show four entries at a time. Inbox rows contain the unread `*`, sender callsign, message preview and age. Sent rows contain delivery state, preview and age. Empty lists display `NO MESSAGE`. Read screens keep sender/recipient and age directly below the common header.

If an FSK transmission is blocked, the popup reports the actual cause: `NO FSK SELECTED`, `TX FREQ BLOCKED`, `FM MODE REQUIRED`, `CONFIG IN PROGRESS` or `BATTERY BLOCK`.

### Access

Press:

F + MENU

to enter Messenger.

| Messenger home | Sent messages |
| --- | --- |
| ![Messenger home](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/messenger-home.png) | ![Messenger Sent list](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/messenger-sent.png) |

| Empty Compose screen | Composing a message |
| --- | --- |
| ![Empty Messenger Compose screen](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/messenger-compose-empty.png) | ![Messenger text composition](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/messenger-compose.png) |

![Messenger Drafts selection](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/messenger-drafts.png)

---

# HEARD and Range Check

Range Check allows GGFW radios to discover each other and estimate communication quality.

### Features

- Ping/Pong Discovery
- Signal Strength Display
- Battery Voltage Reporting
- Multiple Radio Support
- Messenger RF Layer Integration

### Access

Press:

F + 7

This opens HEARD. Press **MENU** there to start a Range Check PING. Results appear as they arrive throughout the complete 12-second collection window.

Use **UP/DOWN** to move through results one entry at a time. The first **EXIT** from Range Check always returns to HEARD, even after browsing results; the next **EXIT** returns to the radio.

### Result Screen

The result screen displays:

- Callsign / Device ID
- RSSI
- Voltage
- Signal Bars

| Empty HEARD list | Recently heard packet |
| --- | --- |
| ![Empty HEARD screen](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/heard-empty.png) | ![HEARD packet details](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/heard-entry.png) |

![HEARD packet list](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/heard-list.png)

| Waiting for PONG replies | Range Check result |
| --- | --- |
| ![Range Check waiting screen](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/range-check-wait.png) | ![Range Check result](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/range-check-result.png) |

---

# Action Picker

The Action Picker provides temporary access to the programmable side-key actions without repeatedly changing the saved key assignment.

1. Briefly press **F**.
2. Hold **SIDE1** or **SIDE2**.
3. Select an action with **UP/DOWN**.
4. Press **MENU** to run it, or **EXIT/F** to cancel.

Each side key remembers its last picker selection. It is available on the main screen, Messenger Home, HEARD/idle Range Check and the normal FM radio screen. Existing Inbox, Sent, Compose, active Range Check and FM editing controls retain their original keys.

![Action Picker](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/action-picker.png)

---

# RF Log Lite

RF Log Lite is GOGUFW's compact RAM-only activity history. It stores the latest **20 completed analog RX/TX events** and shows the direction, memory-channel name or VFO frequency, `MM:SS` duration and age.

- Open **RF LOG** from the Action Picker or assign it directly to a side key.
- Use **UP/DOWN** to move through the list one event at a time.
- Press **MENU / SELECT** to load the selected memory channel or frequency into the active VFO.
- Press **EXIT** to leave without changing the VFO.
- Records are cleared at restart and do not cause external-flash wear.
- Messenger/FSK traffic is intentionally excluded.

See [[RF Log Lite]] for the complete screen and control description.

![RF Log Lite activity history](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/rf-log-lite.png)

---

# CALLTX (Call Tone)

CALLTX provides PMR-style call tones.

### Features

- Multiple Call Tones
- Tone Preview
- Persistent Selection
- Fast Access Shortcut

### Access

Press:

F + 9

### Configuration

Menu:

CllTon

Select the desired tone and use Preview before saving.

`CllVol` selects the low or high tone-generator level. CALLTX completes the current melody phrase and does not append the normal Roger/MDC tail.

---

# FM Radio Channel Naming

One of the unique GGFW features.

Users can assign custom names to FM broadcast memory channels directly from the radio.

### Features

- Custom Station Names
- Persistent Storage
- On-Radio Editing
- CHIRP Compatibility
- Memory Channel Management

### Examples

| Frequency | Name |
|------------|---------|
| 87.5 | LOCAL |
| 91.2 | ROCK |
| 96.8 | NEWS |
| 102.4 | CITY |

### Editing

FM Radio → MENU → CH-NAME

Enter the desired station name using the built-in text editor.

## Live RSSI

The FM menu also contains the global **LIVE RSSI** option for both FM VFO and memory modes:

- **ON** continuously updates the signal bar so the radio or antenna can be positioned for the strongest signal. A `LIVE` label is shown beside the bar.
- **OFF** reads RSSI once after tuning and then freezes the bar. This avoids continuous BK1080 polling and the periodic clicking that may be audible on quiet broadcasts.

**LIVE RSSI** is the first FM menu item in both VFO and memory modes. Occupied save targets show both their channel number and station name, with long names shortened using `..`.

| Named FM memory | FM VFO and tuning scale |
| --- | --- |
| ![Named FM station memory](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/fm-memory.png) | ![FM VFO tuning screen](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/fm-vfo.png) |

---

# Search Frequency and Search Tone

Open **Search Frequency** with **F + 4** and **Search Tone** with **F + STAR**. The result screen shows scan state, frequency and tone in fixed rows.

After a result is found, press **MENU**, select a destination memory with **UP/DOWN** or the number keys, then confirm `SAVE?` with **MENU**. Empty targets are shown as `CH-xxxx`; occupied targets show their channel number and name. Saving returns directly to the selected MR channel without opening the main menu.

Saved search results preserve the power setting active before scanning, use **NARROW** bandwidth and store airband frequencies as **AM**.

| Search Frequency scanning | Search Tone result |
| --- | --- |
| ![Search Frequency scanning](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/search-frequency.png) | ![Completed Search Tone result](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/search-tone-result.png) |

---

# Per-channel Scrambler

The `Scramb` channel menu selects **OFF** or an inversion frequency from **2600 Hz to 3500 Hz**. It is stored independently for each memory channel and can also be edited with the matching CHIRP module. A compact `S` indicator is shown when scrambling is active.

The analog voice scrambler is not encryption and may be restricted by local regulations. Use it only where permitted.

---

# CHIRP Support

GOGUFW 2.3.0 includes a matching custom CHIRP module: `Gogufw_2.3.0_chirp_module.py`. Load it using **File → Load Module**, then select the GOGUFW model under **Quansheng**.

Current support:

- GGFW Memory Layout
- FM Channel Names
- 1024 memory channels and 14 VFO records
- Per-channel **No FSK TX** and **No Roger** columns
- Per-channel Scrambler selection
- GOGUFW side-key actions, including Messenger, HEARD, CALLTX and RF LOG
- Messenger, Range Check and Call Tone settings
- Bulk channel-policy editing through **Properties/Edit → Extra**
- Safe Read/Write Operations

Use the module supplied with your firmware release, including for custom side-key actions.

See [[CHIRP Channel Controls]] for detailed setup instructions, bulk editing, the exact effect of both channel policies and the meaning of their main-screen symbols.

## Memory-channel symbols

| Symbol | Meaning |
| --- | --- |
| Radio-wave/RSS-style icon | This stored channel permits Messenger/Range Check FSK transmission. Its absence means `No FSK TX` is enabled. |
| Musical-note icon | Roger/MDC is globally enabled and this stored channel permits it. Its absence means Roger is globally off or `No Roger` is enabled. |

The upper and lower memory-channel rows show their own state independently. These symbols are not shown in VFO mode because `No FSK TX` and `No Roger` are stored-channel properties.

| Main radio screen | Per-VFO policy indicators |
| --- | --- |
| ![Main radio screen](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/main-radio-screen.png) | ![Main-screen FSK and Roger indicators](https://raw.githubusercontent.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/main/docs/screenshots/main-indicators.png) |

---

# Backlight Controls

GGFW uses the following backlight shortcut system:

### F + 8

Cycle through:

1. Backlight Always ON
2. Backlight Always OFF
3. Normal BackLt Strategy

### F + 9

Reserved for CALLTX.

---

# Building GOGUFW

The preferred local build uses CMake, Ninja and the ARM GNU toolchain:

```bash
cmake --preset Fusion --fresh
cmake --build --preset Fusion
```

Other build methods:

### Docker

```bash
./compile-with-docker.sh Fusion
```

### VS Code

The repository includes VS Code build tasks.

Requirements depend on the selected workflow. The native macOS/Linux build requires CMake, Ninja and the ARM GNU Embedded toolchain. The Docker workflow requires Docker; the repository also includes VS Code tasks.

### GitHub Actions

Automatic builds are supported through GitHub Actions.

---

# Project Goals

The project focuses on:

- Reliable radio messaging
- Practical field communication
- Daily usability
- Stability
- Future compatibility with F4HWN releases

---

# Credits

GOGUFW is based on:

- F4HWN Fusion
- Quansheng UV-K1 platform
- Community testing and feedback

Special thanks to all users who tested Messenger, Range Check, CALLTX, RF Log Lite, FM Naming and other GGFW features throughout development.

---

# Release history

The wiki describes the current firmware rather than repeating per-version changelogs. See the [GitHub releases](https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/releases) for complete historical release notes.
