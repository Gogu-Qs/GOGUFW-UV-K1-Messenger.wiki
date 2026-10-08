# CHIRP Channel Controls

GOGUFW provides two independent policies for each stored radio channel: **No FSK TX** and **No Roger**. They can be configured with the matching `Gogufw_3.0.0_chirp_module.py` module and are not applied to VFO-mode frequencies.

Always use the CHIRP module supplied with the same firmware release. An older module does not understand these packed channel flags and may not preserve them when uploading a channel image.

## Load the GOGUFW module

1. Download `Gogufw_3.0.0_chirp_module.py` from the [GOGUFW 3.0.0 release](https://github.com/Gogu-Qs/GOGUFW-UV-K1-Messenger/releases/tag/v3.0.0).
2. Start CHIRP and choose **File → Load Module**.
3. Select the downloaded module.
4. Use **Radio → Download From Radio** and select **Quansheng → UV-K1 / UV-K5 V3 GOGUFW Messenger**, variant **3.0.0**.
5. Keep a backup copy of the downloaded image before editing or uploading.

## Edit one channel

The normal CHIRP memory table contains visible **No FSK TX** and **No Roger** columns. For a single memory, enable or disable the required option directly in its row.

## Apply an option to several channels

1. Select all channel rows that should receive the same policy.
2. Right-click the selection and open **Properties/Edit**.
3. Open the **Extra** tab.
4. Select **No FSK TX** and/or **No Roger**.
5. Confirm the bulk edit, review the resulting rows and upload the image with **Radio → Upload To Radio**.

## No FSK TX

Enable **No FSK TX** on channels where the radio may receive Messenger traffic but must never transmit digital FSK. Typical examples include amateur repeaters, shared voice channels and memories on which an unattended automatic response would be undesirable.

When enabled, the firmware blocks:

- Messenger wake frames;
- new text messages and retries;
- Range Check PING;
- automatic message ACK;
- automatic Range Check PONG.

It does **not** disable:

- normal analog voice transmission;
- ordinary analog reception;
- Messenger/Range Check FSK reception.

A manually attempted message, resend or PING displays **TX BLOCKED / NO FSK SELECTED** for two seconds and produces four short safety beeps. Other transmission restrictions report their own cause, such as `TX FREQ BLOCKED`, `FM MODE REQUIRED`, `CONFIG IN PROGRESS` or `BATTERY BLOCK`. An automatic ACK or PONG is cancelled silently.

This is an additional safety layer. F Lock, TXLock, supported modulation, battery state and serial-programming safeguards are still checked independently.

## No Roger

Enable **No Roger** when a stored channel should never append the globally selected Roger beep or MDC burst after normal voice PTT. This is useful on repeaters or operating groups where such a tail is discouraged.

The option does not disable DTMF end-of-transmission signaling, CTCSS/DCS tail processing or voice transmission itself. CALLTX never appends Roger/MDC, regardless of this flag, because CALLTX is already an alert melody.

## Main-screen symbols

GOGUFW shows positive capability symbols rather than crossed-out warning icons:

| Display | Meaning |
| --- | --- |
| Radio-wave/RSS-style icon present | FSK TX is allowed on this memory channel; **No FSK TX** is off. |
| Radio-wave/RSS-style icon absent | FSK TX is blocked by **No FSK TX**. |
| Musical-note icon present | Roger/MDC is selected globally and allowed on this memory channel; **No Roger** is off. |
| Musical-note icon absent | Roger is globally disabled or **No Roger** is enabled for this channel. |

The two displayed memory rows are evaluated separately. The symbols are hidden in VFO mode because these policies belong to stored channels. Their fixed positions are designed to remain readable in both Normal and Tiny GUI layouts, including channels using WIDE bandwidth.

## Compatibility note

The flags share previously unused high bits of the stored channel-step byte. GOGUFW 3.0.0 and its matching CHIRP module preserve the six-bit step value and treat erased/default channel records safely. Do not upload a 3.0.0 image using an older custom GOGUFW CHIRP module.
