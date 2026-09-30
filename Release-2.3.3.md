# GOGUFW 2.3.3

GOGUFW 2.3.3 contains the stable changes made since 2.3.1. Version 2.3.2 was used during development and was not published as a stable release.

## FM radio and CHIRP

- The matching CHIRP module initializes erased FM selection and band metadata from uploaded FM memories. This fixes memories not appearing after Reset All or on a fresh radio configuration.
- Empty FM station names can be edited normally, and valid existing FM-name metadata is preserved.
- FM VFO scan displays five dashes while stepping and samples the station RSSI when a station is found. With **LIVE RSSI** enabled, the meter continues to update while tuned.
- The FM RSSI meter, `LIVE` label and `108.0` scale endpoint have corrected alignment.

## Keys, sound and interface

- With the keypad locked, MENU shows `UNLOCK KEYBOARD` on the initial press and its long-press action remains blocked.
- Opening Messenger with **F + MENU** no longer produces a second, unnecessary beep.
- On FM Radio, Messenger Home and HEARD/idle Range Check, the first EXIT clears an active F state and the second EXIT leaves the screen.
- `TX BLOCKED`, empty lists, custom header information and main-screen FSK/Roger icons have refined alignment and spacing.

## Radio compatibility

- BK4829 Scrambler switching follows the known-good Sonic register handling.
- Messenger packet framing, ACK/retry behavior, ping/pong format and the first-attempt wake preamble are unchanged.

## Downloads

- Firmware: `f4hwn.gogufw.v2.3.3.bin`
- CHIRP module: `Gogufw_2.3.3_chirp_module.py`

Always back up the radio with CHIRP before updating, and use the CHIRP module supplied with this release.
