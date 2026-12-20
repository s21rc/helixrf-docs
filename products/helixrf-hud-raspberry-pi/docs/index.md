---
hide:
  - navigation
---

<p class="hrf-eyebrow">Manual · HelixRF HUD for Raspberry Pi</p>

# HelixRF HUD for Raspberry Pi

The HelixRF HUD for Raspberry Pi turns your own Raspberry Pi and any HDMI
monitor or TV into a large display for your radio. It reads the radio over USB
and shows the frequency, mode, meters and the spectrum scope with waterfall.
You work it with a mouse: change band, mode and filter, decode FT8, FT4, CW and
RTTY, follow DX cluster spots on a list and a grayline world map, see the HF
propagation on a MUF map, and follow the radio from a web browser on your home
network.

The HUD runs as an appliance: write the image to a microSD card, plug in the
monitor, mouse and radio, and power up. There is no desktop to set up and no
command line.

<figure markdown>
  ![HelixRF HUD main screen with bar meters, frequency and spectrum scope](assets/images/hud-main-bars.webp){ loading=lazy }
  <figcaption>Main screen: meters, frequency, radio functions and the spectrum scope with waterfall.</figcaption>
</figure>

## What you need

- A **Raspberry Pi 4** (2 GB or more) or a **Raspberry Pi 5**, bought
  separately. HelixRF sells the software only. The list of compatible radios
  is in the [product description](https://helixrf.com/product/helixrf-hud-raspberry-pi/).
- The official Raspberry Pi power supply for your model
- A **microSD card**, 16 GB or more, and a card reader for your PC
- An **HDMI monitor or TV** and a micro-HDMI to HDMI cable. Any size works; the
  HUD fits its picture to the screen (see [Monitors](setup/index.md#monitors)).
- A **USB mouse**. A USB touch screen works too. A keyboard is not needed: the
  HUD has an on-screen keyboard.
- A supported radio and its USB cable ([see Setup](setup/index.md))
- A WiFi network (2.4 or 5 GHz) or a network cable to your router, with
  internet, for the web interface, updates, the clock, the DX cluster and the
  propagation map
- Your activation code, emailed within 72 hours of payment

## What is included

| Feature | Without a licence | With a licence or the trial |
|---|---|---|
| Frequency, mode, meters, spectrum scope and waterfall | Yes | Yes |
| Band, mode, filter and function control from the screen | Yes | Yes |
| DX cluster and grayline map | Yes | Yes |
| [Propagation map](using/index.md#propagation-map) (experimental) | One map after each power-on | A new map every hour |
| Settings, on the screen and in the web interface | Yes | Yes |
| FT8 / FT4 / CW / RTTY decoding | 2-minute preview after each power-on | Yes |
| Web live display | 2-minute preview after each power-on | Yes |
| Network radio server (for [WSJT-X with HelixRF Link](helixrf-link/index.md), wfview and similar software) | No | Yes |

No radio at hand? The [demo radio](setup/index.md#demo-radio) shows every screen
with simulated signals.

A 14-day trial with all features is built in. See
[Getting started](getting-started.md#5-activate-your-licence).

!!! note "Not the same product as the HelixRF USB Display HUD"
    The [HelixRF USB Display HUD](https://docs.helixrf.com/helixrf-usb-display-hud/)
    is the same app for ready-made ESP32-P4 touch displays. Its licences and
    firmware files do not work on a Raspberry Pi, and the Raspberry Pi licences
    do not work on a display.

## Where to go next

<div class="grid cards" markdown>

- **[Getting started](getting-started.md)**
  Write the SD card, connect everything, go online and activate your licence.

- **[Setup](setup/index.md)**
  Connect your radio, set the radio's menu, monitors and network cable.

- **[Using the HUD](using/index.md)**
  Screens, decoding, settings and the web interface.

- **[WSJT-X with HelixRF Link](helixrf-link/index.md)**
  Use WSJT-X on your Windows PC with the HUD, over the network.

- **[Updates](firmware/index.md)**
  Install a new version and read what changed.

</div>

Need a hand? Every HelixRF product includes
[free remote support](https://helixrf.com/remote-support/).
[Buy a licence](https://helixrf.com/product/helixrf-hud-raspberry-pi/) ·
[Download the image](https://github.com/Helixrf/radio_hud_pi/releases/latest).
