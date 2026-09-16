# GOGUFW for Quansheng UV-K1 / UV-K5 V3

## Overview

GOGUFW is a custom firmware for the Quansheng UV-K1 / UV-K5 V3 based on the F4HWN Fusion firmware.

The project focuses on practical radio-to-radio communication features while preserving the stability and usability of the original F4HWN platform.

Current stable release: **[GOGUFW 2.0.2](https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/releases/tag/v2.0.2)**.

Download `f4hwn.gogufw.v2.0.2.bin` and the matching `Gogufw_2.0.2_chirp_module.py` from that release. This firmware is for **UV-K1 / UV-K5 V3**, not UV-K5 V1/V2. GOGUFW Lite is a separate firmware for UV-K5 V1.

## Quick shortcuts

| Function | How to open |
| --- | --- |
| Messenger | **F + MENU** |
| HEARD / Range Check | **F + 7**, then **MENU** to send a PING |
| Spectrum | **F + 5** |
| CALLTX | **F + 9** |
| Survival Mode | Hold **PTT + MENU while powering on** (default SetKey) |
| Multiboot selector | Hold **MENU while powering on**, without PTT |

## Survival Mode

A simplified session for basic voice communication, designed to reduce distractions and help conserve battery. Messenger/FSK, HEARD/Range Check, scanning, FM radio and Spectrum are unavailable; Dual Watch, cross-band operation and VOX are disabled for the session. The menu shows only the first 17 basic radio items.

Hold **PTT + the key selected in SetKey while powering on**. The default is **MENU**. Restart normally to leave Survival Mode. Entering the mode does not save its temporary overrides to EEPROM.

See [[Survival Mode]] for the full instructions and the distinction from normal **BatSav**.

## Memory Spectrum

Press **F + 5** from **MR** to scan stored channels, or from **VFO** to scan a frequency range. Memory Spectrum emphasizes channel names and uses manual operation.

Press **PTT once** to listen to a peak. Press **PTT again** in the peak view to open the stored channel (MR) or transfer the frequency to the active VFO, without transmitting. The radio returns to the main screen.

## Multiboot in 2.0.0

GOGUFW supports the official F4HWN 6.0.0 multiboot format and can run as Main or in a compatible slot. Hold **MENU at power-on without PTT** to open the selector. UV Studio can manage firmware slots.

Each slot uses its own settings bank by default. **SetCfg** can select a compatible bank; normal restarts retain that selection, while returning from another firmware restores the slot's own bank. Calibration and the boot logo remain shared. Back up the radio before first using multiboot, and do not interrupt `Init Main`.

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

### Access

Press:

F + MENU

to enter Messenger.

---

# Range Check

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

### Result Screen

The result screen displays:

- Callsign / Device ID
- RSSI
- Voltage
- Signal Bars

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

---

# CHIRP Support

GOGUFW 2.0.2 includes a matching custom CHIRP module: `Gogufw_2.0.2_chirp_module.py`. Load it using **File → Load Module**, then select the GOGUFW model under **Quansheng**.

Current support:

- GGFW Memory Layout
- FM Channel Names
- Per-channel **No FSK TX** and **No Roger** columns
- Bulk channel-policy editing through **Properties/Edit → Extra**
- Safe Read/Write Operations

Use the module supplied with your firmware release, including for custom side-key actions.

See [[CHIRP Channel Controls]] for detailed setup instructions, bulk editing, the exact effect of both channel policies and the meaning of their main-screen symbols.

## Memory-channel symbols in 2.0.2

| Symbol | Meaning |
| --- | --- |
| Radio-wave/RSS-style icon | This stored channel permits Messenger/Range Check FSK transmission. Its absence means `No FSK TX` is enabled. |
| Musical-note icon | Roger/MDC is globally enabled and this stored channel permits it. Its absence means Roger is globally off or `No Roger` is enabled. |

The upper and lower memory-channel rows show their own state independently. These symbols are not shown in VFO mode because `No FSK TX` and `No Roger` are stored-channel properties.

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
cmake --preset Fusion
cmake --build --preset Fusion
```

Other build methods:

### Docker

```bash
./compile-with-docker.sh Fusion
```

### VS Code

The repository includes VS Code build tasks.

Requirements:

- Docker
- VS Code
- C/C++ Extension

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

Special thanks to all users who tested Messenger, Range Check, CALLTX, FM Naming and other GGFW features throughout development.

---

# Changelog Summary

## v2.0.2 — current stable release

- Adds per-memory-channel `No FSK TX` and `No Roger` controls, with normal CHIRP columns and bulk editing under **Properties/Edit → Extra**.
- Adds radio-wave and musical-note main-screen symbols showing when FSK TX and Roger/MDC are available on each memory channel.
- Blocks wake, message, retry, PING, ACK and PONG transmission on `No FSK TX` channels while preserving voice TX and FSK reception.
- Prevents CALLTX from appending a Roger/MDC tail and completes every call melody without clipping its final note.
- Makes FM station-name digit entry react as soon as the long-press threshold is reached.
- Improves Memory Spectrum spacing between the manual threshold readout and long channel names.

## v2.0.0

- Official F4HWN 6.0.0-compatible multiboot and configuration banks.
- UV Studio Firmware Slots support and matching CHIRP module.
- Messenger wake/receive timing and Dual Watch hold improvements.
- Full 12-second PONG collection with results displayed immediately.
- Callsign and channel-name editor fixes.
- Retains Memory Spectrum and safe second-PTT channel/frequency selection from 1.3.0.
- Removes Beam, QR display, MEM display, Scan RSSI and Scan Progress to make space for multiboot.

Survival Mode is an existing GOGUFW feature documented here; it was not newly introduced in 2.0.0.

## v0.5.18

- Messenger improvements
- ACK/Retry enhancements
- Range Check stability updates
- Updated Pong timing logic
- FM Naming support
- CALLTX improvements
- CHIRP support updates
- F+8 three-state backlight system
- SysInfo cleanup

## v0.3.12

Previous public release.

See the [release history](https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/releases) for complete release notes.
