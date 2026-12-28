# Release notes

The latest firmware is always available from
[GitHub → Helixrf/radio_hud → Releases](https://github.com/Helixrf/radio_hud/releases/latest).
Install it from the web interface as described in
[Update the firmware](../getting-started.md#5-update-the-firmware).

## 0.8.9 (latest)

- Support for one more 7-inch display (1024 × 600): Guition JC1060F570C_I_W_Y,
  with an ESP32-S31 chip. Its file ends in `-s31.bin`:
  [which file?](../getting-started.md#which-file) Its
  [network socket](../setup/index.md#network-cable-lan) works too. Tried with an
  IC-7300; not yet tried: the network socket with a cable, transmitting. Please
  report problems.
- [RTTY decoder](../using/index.md#rtty) rewritten and tested on recordings of real
  contest signals: it finds the signal by itself, prints nothing without one,
  copes with fading, and has a waterfall and a tuning scope. Tap a signal to lock
  it.
- [Tuning buttons](../using/index.md#tuning-buttons): 1 Hz step added.

## 0.8.8

- [Tuning buttons](../using/index.md#tuning-buttons) at the bottom left of the
  main screen: tap for one step, hold to tune faster. Step 10 Hz, 100 Hz, 1 kHz
  or 5 kHz.
- The frequency is shown down to 1 Hz (14.074.000) on the HUD and in the web
  interface.
- Guition JC1060P470C_I_W_Y: the
  [network socket](../setup/index.md#network-cable-lan) can be used, next to WiFi
  or instead of it. New tab **Settings → LAN**. It has not been tried with a cable
  yet: please report problems.
- A firmware upload while the start picture was showing could restart the HUD.
  Fixed.

The `chipv3` files for the JC1060P470C_I_W and the Waveshare display have not been
tried on a display yet.

## 0.8.7

- Support for two more 7-inch displays (1024 × 600): Guition JC1060P470C_I_W and
  Waveshare ESP32-P4-WIFI6-Touch-LCD-7B. The Guition is not the same as the
  JC1060P470C_I_W_Y, which was supported before:
  [which file?](../getting-started.md#which-file)
- Web interface: a browser that stopped reading the live view, for example on a
  sleeping phone, could block all web pages for a minute or more. Fixed.
- IC-7300: the power meter scale is corrected (10 W was shown as 15 W).
- IC-9700: the HUD picks the radio's CI-V port when both of its USB ports are
  seen, shows DV and DD mode, and uses this radio's power and current scales. It
  no longer sends a tuner command the radio does not have.

The `chipv3` files for the two new displays have not been tried on a display yet.

!!! note "JC1060P470C_I_W: files replaced on 14 December 2026"
    With the first 0.8.7 files for this display, one tap could type the same key
    several times. If that happens on yours, download the file again and install
    it. The version number is still 0.8.7.

## 0.8.6

- [Propagation map](../using/index.md#propagation-map) (experimental): a world
  map of the MUF in the HamClock colours, updated every hour, with the solar
  flux, A and K index. Needs the HelixRF server and outside data sources.
- [Grid square](../using/index.md#station) in **Settings → Station**. Your home
  is marked on the propagation map and the grayline map.
- New tab [Settings → Propagation](../using/index.md#propagation), with a switch
  to turn the map off.
- New sun symbol on the grayline map.
- The install statistics are sent over HTTPS.
- JC8012P4A1C display: if the touch chip does not start, the HUD tries a second
  way to start it.

## 0.8.5

- Support for a 7-inch display (Guition JC1060P470C, 1024 × 600).
- Support for displays with ESP32-P4 chip revision v1.x. There is now one file
  for each display and chip revision:
  [which file?](../getting-started.md#which-file)
- The HUD refuses a firmware file made for another display.
- [Demo radio](../setup/index.md#demo-radio): a tour of every screen with
  simulated signals, no radio needed. A new HUD starts with it until you choose
  your radio.
- Cleaner HELIXRF logo on the start screen and the Info screen.
- The Info screen shows which display the firmware is for.
- The network log port (TCP 2323) and its built-in key are removed.

!!! note "Updating from 0.8.4 or earlier"
    Choose the file with the same display name as the one you installed, ending
    in `chipv3`. Older versions do not check the display model.

## 0.8.4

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
- The same firmware file for the first USB install and updates over WiFi.
