GOGUFW Messenger Wiki

Introduction

GOGUFW Messenger is a text messaging system integrated into the Quansheng UV-K1 firmware.
It allows nearby radios running compatible GOGUFW builds to exchange short digital text messages over RF using the BK4829 FSK modem.

Current firmware family:

* GOGUFW 0.3.x
* Based on F4HWN Fusion
* Device target: UV-K1 / BK4829

⸻

Features

* RF text messaging
* Inbox / Sent / Drafts
* ACK + automatic retry
* Message notification icon + beep
* Persistent drafts
* T9 keypad text input
* Hidden debug/settings menu
* Optional hop support (experimental)
* Compatible GOGUFW-to-GOGUFW messaging

⸻

Entering Messenger

From the main radio screen:

* Press:

F + MENU

This opens the Messenger application.

⸻

Messenger Screens

Inbox

Received messages.

Functions:

* Read messages
* Scroll message list
* Open message details
* Reply
* Delete

Unread messages show an envelope notification icon.

⸻

Sent

Previously transmitted messages.

Status symbols:

* ? = waiting for ACK
* + = ACK received
* x = failed after retry

⸻

Drafts

Saved draft messages.

Drafts persist after power off.

⸻

Compose

Create a new message.

Current versions use broadcast messaging by default.

⸻

T9 Text Input

GOGUFW uses classic multi-tap T9 input.

Modes:

Modes changes with * button.

* B = UPPERCASE letters
* b = lowercase letters
* 2 = numeric mode

Examples:

Key 2:

* B mode: A → B → C → A…
* b mode: a → b → c → a…
* 2 mode: 2

Behavior:

* Long press inserts the number directly
* Character auto-commit timeout ≈ 800 ms
* After timeout, pressing the same key starts a new character

Example:

To type:

CA

Press:

222 → wait → 2

⸻

RF Messaging Behavior

ACK System

When a message is received:

* Receiver sends ACK automatically
* Sender updates Sent status to +

If ACK is not received:

* One automatic retry is performed

If ACK is not received after second retry:

* Sender updates Sent status to x
⸻

Duplicate Protection

Duplicate retries are filtered using:

* FROM
* MSGID

This prevents:

* duplicate inbox entries
* duplicate unread notifications
* duplicate beeps

⸻

Hidden Messenger Menu

Open hidden menu from Messenger settings/debug area.

Current options:

MSGDBG

Enable/disable debug display.

Values:

* OFF
* ON

⸻

MSGHOP

Hop relay count.

Values:

* OFF
* 1
* 2
* 3
* 4
* 5

⸻

SysInfo QR Codes

SysInfo contains QR shortcuts.

CODE

Opens:

https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger

⸻

TELEGRAM

Opens:

https://t.me/quansheng_V3_K1/20183

⸻

Recommended Usage

For best messaging reliability:

* Use same firmware generation on both radios
* Use same bandwidth/channel settings
* Keep radios in range
* Avoid active scanning during messaging
* Wait for ACK confirmation before assuming delivery

⸻

Known Limitations

* Messaging is not encrypted
* Long range depends on RF conditions
* Hop support is experimental (not added now)
* Current versions are optimized for GOGUFW-to-GOGUFW communication

⸻

Credits

* F4HWN Fusion base firmware
* GOGUFW Messenger integration
* UV-K1 / BK4829 reverse engineering community