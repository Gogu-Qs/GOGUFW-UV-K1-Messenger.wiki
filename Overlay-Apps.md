# Overlay Apps

GOGUFW 3.0.0 adds a 16-slot overlay-app system adapted from the F4HWN 6.1.0 implementation. App code is stored in external Flash and loaded into a 4 KiB RAM overlay when launched. The **GOGUFW Apps** screen shows occupied slots only and keeps the normal status bar, RX indicator and received audio active.

## Install apps with UV Studio

Use [Armel's UV Studio v1.6.0](https://armel.github.io/uvstudio/). Earlier versions do not support the 16-slot app format used by GOGUFW 3.0.0.

1. Download the required app ZIP from the [GOGUFW 3.0.0 release](https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/releases/tag/v3.0.0).
2. Extract the ZIP to obtain the `.app` file.
3. Start the radio normally; app management does not use DFU mode.
4. Connect the data cable and open UV Studio v1.6.0.
5. Open **Apps**, choose a free slot and select the extracted `.app` file.
6. Wait for writing and verification to finish before disconnecting the cable.

GitHub does not accept raw `.app` files as release assets, so GOGUFW distributes each one in a ZIP archive. UV Studio needs the extracted `.app`, not the ZIP itself.

## Required Search app

`Search-v1.1-gogu.app` is required for both search tools:

- **F + 4** opens Search Frequency.
- **F + STAR** opens Search Tone.

Search Frequency and Search Tone were moved from internal firmware Flash into a single overlay app because the firmware had reached the available internal-Flash limit. Their shortcuts, interface, scan behavior and complete channel-save workflow remain the same. If Search is not installed, those two features are unavailable.

Download and extract [`Search-v1.1-gogu.zip`](https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/releases/download/v3.0.0/Search-v1.1-gogu.zip), then install the contained `.app` into any free slot.

## Experimental APRS Edit bonus

`APRSEdit-message-only-v1.0-gogu.app` is an optional companion for Armel's original APRS TX overlay app. It changes and saves the 23-character APRS message/comment used when APRS TX transmits.

I made APRS Edit for my own tests and am sharing it only as an experimental bonus for anyone who wants to try it. Please do not ask why it was implemented this way or treat it as a standard firmware feature.

- Armel's APRS TX app must already be installed in another slot.
- APRS Edit changes only the message/comment. APRS TX manages its own coordinates, callsign/SSID, path and symbol.
- The save bridge uses GOGUFW's specific app-storage path. Other firmware builds may save app data differently, so APRS Edit may not work correctly outside GOGUFW.
- Reinstalling APRS TX restores its bundled default message. Run APRS Edit again afterward to restore a custom message.

Download and extract [`APRSEdit-message-only-v1.0-gogu.zip`](https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/releases/download/v3.0.0/APRSEdit-message-only-v1.0-gogu.zip) if you want to experiment with it.
