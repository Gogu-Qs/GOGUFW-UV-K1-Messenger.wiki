# GOGUFW for Quansheng UV-K1

## Overview

GOGUFW is a custom firmware for the Quansheng UV-K1 based on the F4HWN Fusion firmware.

The project focuses on practical radio-to-radio communication features while preserving the stability and usability of the original F4HWN platform.

Current stable release: **v0.5.18**

---

# Main Features

## Messenger

Messenger is the flagship feature of GOGUFW.

It allows text messaging directly between UV-K1 radios using the built-in FSK modem.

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

GGFW includes an experimental CHIRP driver.

Current support:

- GGFW Memory Layout
- FM Channel Names
- Safe Read/Write Operations

Additional GGFW-specific features may be added in future releases.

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

Supported build methods:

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

This release represents the largest update since v0.3.12.