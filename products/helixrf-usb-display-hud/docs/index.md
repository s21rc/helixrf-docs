---
hide:
  - navigation
---

<p class="hrf-eyebrow">Manual · HelixRF USB Display HUD</p>

# HelixRF USB Display HUD

The HelixRF USB Display HUD is a large touch display for your radio. It reads the
radio over USB and shows the frequency, mode, meters and the spectrum scope with
waterfall. You can change band, mode and filter from the
screen, decode FT8, FT4, CW and RTTY, follow DX cluster spots on a list and a
grayline world map, see the HF propagation on a MUF map, and follow the radio
from a web browser on your home network.

This manual covers all firmware versions unless a section says otherwise.

<figure markdown>
  ![HelixRF USB Display HUD main screen with bar meters, frequency and spectrum scope](assets/images/hud-main-bars.webp){ loading=lazy }
  <figcaption>Main screen: meters, frequency, radio functions and the spectrum scope with waterfall.</figcaption>
</figure>

## What you need

- A compatible display, bought separately. HelixRF sells the app only. The
  list of compatible displays and radios is in the
  [product description](https://helixrf.com/product/helixrf-external-usb-radio-display-app/)
  and grows over time. The app looks and works the same on every display, so
  the screenshots in this manual apply to all of them.
- A PC with Chrome or Edge and a USB cable, to install the app the first time
- A supported radio connected by USB ([see Setup](setup/index.md))
- A USB-C power supply for the display, 5 V / 2 A or more
- A 2.4 GHz WiFi network with internet for the web interface, firmware updates,
  the clock, the DX cluster, the propagation map and the network radio server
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
[Getting started](getting-started.md#4-activate-your-licence).

## Where to go next

<div class="grid cards" markdown>

- **[Getting started](getting-started.md)**
  Install, connect to WiFi and activate your licence.

- **[Setup](setup/index.md)**
  Connect your radio and set the radio's menu.

- **[Using the app](using/index.md)**
  Screens, decoding, settings and the web interface.

- **[WSJT-X with HelixRF Link](helixrf-link/index.md)**
  Use WSJT-X on your Windows PC with the HUD, over the network.

- **[Firmware](firmware/index.md)**
  Download, update and release notes.

</div>

Need a hand? Every HelixRF product includes
[free remote support](https://helixrf.com/remote-support/).
[Buy a licence](https://helixrf.com/product/helixrf-external-usb-radio-display-app/) ·
[Download the firmware](https://github.com/Helixrf/radio_hud/releases/latest).
