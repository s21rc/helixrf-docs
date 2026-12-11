# Release notes

The latest firmware is always available from
[GitHub → Helixrf/radio_hud → Releases](https://github.com/Helixrf/radio_hud/releases/latest).
Install it from the web interface as described in
[Update the firmware](../getting-started.md#5-update-the-firmware).

## 0.8.4 (latest)

- [Set up WiFi with your phone](../getting-started.md#with-your-phone-no-typing-on-the-hud):
  **Settings → WiFi → Setup with phone** shows two QR codes. The phone joins
  the HUD's setup hotspot, picks your network and sends the password. No
  typing on the HUD.
- **Forget network** on the WiFi tab disconnects the HUD and erases its saved
  network.

## 0.8.3

First release.

- Main screen with frequency, mode, filter, split and tuner status, S / Po, SWR,
  ALC, Vd and Id meters, and the radio's spectrum scope with waterfall. UTC
  clock with seconds.
- Three meter faces: Bars, Analog and Vintage.
- Touch control: band, mode, filter and frequency panels, tap-to-tune on the
  scope, preamp, attenuator, AGC, noise blanker and noise reduction.
- FT8, FT4, CW and RTTY decoding from the radio's USB audio, with DXCC country
  names. CW has two decoders: NEURAL (default) and CLASSIC.
- [DX cluster](../using/index.md#dx-cluster): live spots with call, mode and
  band filters, frequencies coloured by band, your own spots highlighted, and
  tap a spot to tune. Uses your own cluster server, or a public cluster chosen
  automatically when none is set or yours cannot be reached.
- [Grayline map](../using/index.md#grayline-map): day and night shading, DXCC
  prefixes, the sun position, and the DX cluster spots of the last 15 minutes.
- Web interface: live mirror of the main screen with tap-to-tune, settings,
  licence and firmware update over WiFi, with an optional access PIN.
- Network radio server for wfview and similar LAN-radio software, with remote
  transmit off by default.
- Licence activation by Device ID, and a 14-day trial.
- One firmware file for both the first USB install and updates over WiFi.
