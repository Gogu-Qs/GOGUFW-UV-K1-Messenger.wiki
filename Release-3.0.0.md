# GOGUFW 3.0.0

GOGUFW 3.0.0 introduces the 16-slot overlay-app system while retaining the built-in FM radio, Screenshot and CHIRP support.

## Search app requirement

Search Frequency and Search Tone now live in the required `Search-v1.1-gogu.app`. This change was necessary because internal firmware Flash was full. The app preserves the original **F + 4** and **F + STAR** shortcuts, user interface, scanning behavior and channel-save flow.

Download `Search-v1.1-gogu.zip`, extract it, and install the contained `.app` with [Armel's UV Studio v1.6.0](https://armel.github.io/uvstudio/). See [[Overlay Apps]] for the complete instructions.

## Other changes

- Added 16 external-Flash app slots and the **GOGUFW Apps** menu.
- The Apps menu lists only installed apps and shows an occupied-slot counter.
- The Apps screen continues updating the status bar and RX indicator and plays received audio.
- FM Radio remains inside the firmware.
- Screenshot remains enabled.
- DTMF Live was removed to recover firmware space.
- Added an optional experimental APRS Edit bonus for changing the message/comment used by Armel's APRS TX app on GOGUFW.

APRS Edit was made for personal testing and is shared as-is for experimenters. Please do not ask why it was implemented this way. Its save bridge is GOGUFW-specific and may not work with other firmware because their app-storage path can differ.

## Downloads

- [GOGUFW 3.0.0 firmware](https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/releases/download/v3.0.0/f4hwn.gogufw.v3.0.0.bin)
- [Required Search app ZIP](https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/releases/download/v3.0.0/Search-v1.1-gogu.zip)
- [Optional experimental APRS Edit ZIP](https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/releases/download/v3.0.0/APRSEdit-message-only-v1.0-gogu.zip)
- [Matching GOGUFW 3.0.0 CHIRP module](https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/releases/download/v3.0.0/Gogufw_3.0.0_chirp_module.py)

## Build information

- Multiboot image: 120,828 / 120,832 bytes (4 bytes free)
- Firmware Flash usage: 119,908 / 120,832 bytes
- Search app code: 2,984 / 4,096 bytes
- APRS Edit app code: 1,652 / 4,096 bytes

Back up the radio with CHIRP before updating, use the CHIRP module supplied with this release, and do not interrupt Flash or app-slot writes.
