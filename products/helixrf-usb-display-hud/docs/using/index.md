# Using the app

## Main screen

The main screen shows the radio at a glance. Most items are also buttons: tap
them to change the radio.

<figure markdown>
  ![Main screen with bar meters, frequency, function chips and spectrum scope](../assets/images/hud-main-bars.webp){ loading=lazy }
  <figcaption>Main screen with the Bars meter face.</figcaption>
</figure>

### Top bar

| Item | Shows | Tap to |
|---|---|---|
| **TX** | Red while the radio transmits. | — |
| Mode (for example **USB-D**) | The radio's mode. **-D** means data mode is on. | Open the [mode panel](#mode-and-filter). |
| **FIL1** / **FIL2** / **FIL3** | The selected filter. | Open the mode panel. |
| **SPLIT** | Amber while split is on. | Switch split on or off. |
| **TUNE** | Green while the antenna tuner is on; **TUNING** while it tunes. | Tap: tuner on or off. Touch and hold: start a tune (the radio transmits a carrier). |
| USB icon | Green: the radio is answering. Red: no radio or no CI-V reply. | — |
| WiFi icon | Signal strength of the WiFi link. | — |
| Network icon | Only shown when the network radio server is on. Grey: waiting. Blue: a client is connected. Red: the network is keying the radio. | — |
| Clock | UTC with seconds (`UTC 15:16:05`), set from the internet. Shows `UTC --:--:--` until the clock is known. | — |

### Meters and frequency

| Item | Shows | Tap to |
|---|---|---|
| **S** | Signal strength, S1 to S9+60. Becomes **Po** (output power) while transmitting. | — |
| **SWR**, **ALC** | Transmit meters. | — |
| **Vd**, **Id** | The radio's supply voltage and drain current. | — |
| Frequency | The main VFO frequency in MHz. | Open the [band panel](#band). |
| **A/B** | The other VFO's frequency. | Swap VFO A and B. |

### Function chips

| Chip | Tap to |
|---|---|
| **P.AMP1** / **P.AMP2** | Step the preamp: off → P.AMP1 → P.AMP2 → off. (IC-9700 and IC-905: one preamp.) |
| **ATT** | Attenuator on or off (20 dB; 10 dB on the IC-9700 and IC-905). |
| **AGC-F** / **AGC-M** / **AGC-S** | Step the AGC: fast → mid → slow. |
| **NB** | Noise blanker on or off. |
| **NR** | Noise reduction on or off. |
| **PWR** | Shows the RF power setting. Display only. |
| **SPAN** | Shows the scope span. Display only. |
| **REF** | Shows the scope reference level. Display only. |

A blue chip is on; a grey chip is off.

### Spectrum scope and waterfall

The scope shows the radio's own spectrum data. **CENTER** or **FIX** at the top
left is the radio's scope mode. The white line marks the operating frequency.

**Tap the spectrum or the waterfall to tune there** (in 100 Hz steps).

### Tuning buttons

The buttons at the bottom left work like the radio's tuning knob (from 0.8.8).

| Button | What it does |
|---|---|
| **‹** / **›** | Tap: one step down or up. Touch and hold: keeps tuning, and speeds up the longer you hold. |
| Step (for example **10 Hz**) | Tap to change the step: 10 Hz → 100 Hz → 1 kHz → 5 kHz → 1 Hz (1 Hz from 0.8.9). The HUD remembers it. |

If the frequency is between two steps, the first tap goes to the next full step:
with 1 kHz, 14.074.370 becomes 14.075.000. The buttons do nothing while the radio
transmits.

### Other screens

The other buttons under the waterfall open the other screens: **PROPAGATION** the
[propagation map](#propagation-map), **MAP** the
[grayline map](#grayline-map), **CLUSTER** the [DX cluster](#dx-cluster),
**DECODE** the [decode screen](#decode-screen) and **SETTINGS**
[Settings](#settings).

## Meter faces

There are three meter faces. **Swipe left or right over the meter area** (between
the two orange lines) to switch. Choose the face shown at start-up in
**Settings → Display → Main screen face at start-up**.

| Face | Look |
|---|---|
| Bars | Bar meters for S, SWR, ALC, Vd and Id (picture above). |
| Analog | A dark dial with one needle: S on receive, Po on transmit. |
| Vintage | The same dial with a warm, back-lit look. |

<figure markdown>
  ![Main screen with the Analog meter face](../assets/images/hud-main-analog.webp){ loading=lazy }
  <figcaption>Analog face.</figcaption>
</figure>

<figure markdown>
  ![Main screen with the Vintage meter face](../assets/images/hud-main-vintage.webp){ loading=lazy }
  <figcaption>Vintage face.</figcaption>
</figure>

## Band, mode and frequency panels

A panel opens over the meters. Tap anywhere else to close it; it also closes
after 10 seconds without a touch.

### Band

Tap the frequency to open the band panel.

<figure markdown>
  ![Band panel with buttons from 160 m to 6 m and an F-INP button](../assets/images/popup-band.webp){ loading=lazy }
  <figcaption>Band panel. The current band is orange.</figcaption>
</figure>

Each button shows the band, the frequency and the mode you will go to. The HUD
remembers the last frequency and mode you used on each band. For bands you have
not used since power-on, it reads the radio's band stacking register. Only the
bands your radio model has are shown.

Tap **F-INP** to type a frequency.

### Frequency keypad (F-INP)

<figure markdown>
  ![Frequency keypad with digits, decimal point, backspace, CE and ENT](../assets/images/popup-keypad.webp){ loading=lazy }
  <figcaption>Frequency keypad.</figcaption>
</figure>

1. Type the frequency. With a decimal point it is in MHz (`14.074`); without one
   it is in kHz (`14074`).
2. Tap **ENT** to tune. **⌫** deletes one digit; **CE** clears the entry.

The **now** line shows the current frequency. Frequencies outside 30 kHz to
11 GHz show **out of range**.

### Mode and filter

Tap the mode or filter badge to open the mode panel.

<figure markdown>
  ![Mode panel with LSB, USB, CW, CW-R, RTTY, RTTY-R, AM, FM, DATA and filter buttons](../assets/images/popup-mode.webp){ loading=lazy }
  <figcaption>Mode panel.</figcaption>
</figure>

| Button | Does |
|---|---|
| **LSB**, **USB**, **CW**, **CW-R**, **RTTY**, **RTTY-R**, **AM**, **FM** | Set the mode. |
| **DATA** | Data mode on or off (for example USB → USB-D). |
| **FIL1**, **FIL2**, **FIL3** | Select the filter. |

## Decode screen

Tap **DECODE** on the main screen. The decoder uses the radio's USB receive audio.
Tap **HUD** to go back and **Clear** to empty the list.

Choose the mode with the buttons along the top: **FT8**, **FT4**, **RTTY** and
**CW**. Greyed-out modes (JT65, JT9, WSPR, Q65, FST4, MSK144) are not available
yet. The HUD remembers the last mode.

Decoding needs a licence or the trial. Without one, it runs for 2 minutes after
each power-on, then shows **Preview ended**.

### FT8 and FT4

<figure markdown>
  ![FT8 decode screen with audio waterfall and a list of decoded messages](../assets/images/decode-ft8.webp){ loading=lazy }
  <figcaption>FT8 decoding.</figcaption>
</figure>

The waterfall shows the audio passband (0 to about 3000 Hz). Each decode cycle
adds lines to the list:

| Column | Shows |
|---|---|
| **UTC** | Start time of the cycle. |
| **dB** | Signal-to-noise ratio. |
| **DT** | Time offset in seconds. |
| **Freq** | Audio frequency in Hz. |
| **Message** | The decoded message. |
| **Entity** | The DXCC country of the sending station. |

Messages are coloured: **green** for CQ calls, **yellow** for signal reports,
**orange** for 73 and RR73. Messages with your own call sign (set in
**Settings → Station**) are highlighted.

FT8 and FT4 need the correct time. The HUD sets its clock from the internet over
WiFi.

### CW

<figure markdown>
  ![CW decode screen with tone, speed and signal-to-noise status, NEURAL and AUTO buttons, live text, the audio waterfall and a list of decoded lines](../assets/images/decode-cw.webp){ loading=lazy }
  <figcaption>CW decoding on a busy contest band.</figcaption>
</figure>

The status line shows the tone frequency, the speed in WPM, the signal-to-noise
ratio and the audio level. The decoder follows the strongest signal near the
radio's CW pitch.

Text appears above the waterfall as it is received. Each finished line moves to
the list, newest at the top, with its time (UTC), signal-to-noise ratio (dB),
speed (WPM) and tone (Hz).

- **Tap the waterfall** on a signal to lock the decoder to that tone.
- Tap **AUTO** to unlock it again.
- **NEURAL** / **CLASSIC** switches between the two CW decoders. NEURAL gives far
  less junk text from noise; CLASSIC is the traditional decoder. Both do well on
  clean signals.

### RTTY

<figure markdown>
  ![RTTY decode screen with the tuning scope on the left, the status line, an audio waterfall around the mark and space tones and the empty text list](../assets/images/decode-rtty.webp){ loading=lazy }
  <figcaption>RTTY screen (from 0.8.9), here without a signal.</figcaption>
</figure>

RTTY at 45.45 Bd and 170 Hz shift, normal or reverse (from 0.8.9):

- The decoder **finds the signal by itself** between 900 and 2700 Hz. Without a
  signal it prints nothing.
- The **waterfall** shows 500 Hz around the mark and space tones. **Tap a
  signal** to lock the decoder to it; **AUTO** searches again.
- The **tuning scope** on the left shows two crossed ellipses when a signal is
  tuned in well.
- The status line shows the mark and space tones, **LOCKED**, the
  signal-to-noise ratio, **NORMAL** or **REVERSE**, and the audio level.
- The text appears about one second late: the decoder waits until several
  characters fit together.

## DX cluster

Tap **CLUSTER** on the main screen. The HUD connects to a DX cluster over the
internet and lists the spots, newest on top. **Tap a spot to tune the radio to
its frequency and mode** and go back to the main screen.

<figure markdown>
  ![DX cluster screen with connection buttons, call, mode and band filters, and a list of spots](../assets/images/dx-cluster.webp){ loading=lazy }
  <figcaption>DX cluster screen.</figcaption>
</figure>

The cluster needs WiFi with internet and your call sign in
**Settings → Station**. It logs in with that call sign.

### Connection

| Button | Does |
|---|---|
| **CONNECT** / **DISCONNECT** | Switch the cluster connection on or off. |
| **Keep running** / **Only here** | **Keep running**: stay connected all the time. **Only here**: connect only while the cluster or map screen is open (and for 2 minutes after). |
| **Server** | Set your own cluster server as `host:port`, for example `DXC.VE7CC.NET:23`. |
| **Clear** | Empty the spot list. |
| **HUD** | Back to the main screen. |

The text next to the title shows the state: the server and your call sign when
connected, or what is happening (connecting, waiting for WiFi, retrying).

**Which server is used:** the HUD always tries your own server first. If the
**Server** field is empty, or your server cannot be reached, it picks another
one at random from a built-in list of well-known public clusters, and keeps
trying until one works. If a server stops sending spots for 5 minutes, the HUD
reconnects. After a connection drops it starts again with your own server.

### Filters

| Filter | Use |
|---|---|
| **Call** | Show only some call signs. Tap to type, **CLR** to remove. `S21*` = starting with S21, `*ABC` = ending with ABC, `S2?A` = one any letter, `!W1*` = hide W1…, a comma separates several patterns. |
| Mode buttons | **CW**, **SSB**, **FT8**, **FT4**, **RTTY**, **DIGI**. Tap to select one or more; **ALL** shows every mode. |
| Band buttons | **160** to **70cm**. Tap to select one or more; **ALL** shows every band. |

The filters are saved and also apply to the spots on the
[grayline map](#grayline-map).

### Spot list

| Column | Shows |
|---|---|
| **UTC** | Time of the spot. |
| **kHz** | Frequency, coloured by band (the same colours as the map legend). Grey: outside the bands the HUD knows, for example a microwave spot. |
| **DX** | The station spotted. |
| **Entity** | Its DXCC country. |
| **Mode** | The mode, from the spot comment or the band plan. Coloured: **amber** CW, **green** SSB, **cyan** FT4. |
| **Comment** | The spotter's comment. |
| **Spotter** | Who sent the spot. |

**Spots of your own call sign** are highlighted with an amber row and a bar at
the left. A station spotted again on the same band and mode replaces its older
line.

## Grayline map

Tap **MAP** on the main screen.

<figure markdown>
  ![World map with day and night shading, DXCC prefixes, the sun position and coloured spot lines](../assets/images/grayline-map.webp){ loading=lazy }
  <figcaption>Grayline map with DX cluster spots.</figcaption>
</figure>

The map shows the countries with their DXCC prefixes, and the part of the world
in daylight, twilight and night for the current time. The grayline, the
twilight band between day and night, is where long-distance propagation is
often best. The sun symbol marks where the sun is overhead; the text next to the
title gives its position. The house marks your own
[grid square](#station) (from 0.8.6). The map updates every minute, and the clock at the top
shows UTC.

**Spots:** with **SPOTS ON**, the map draws a line from each spotter to the
station spotted, in the band colour, with a dot at the station's end. Only
spots from the last 15 minutes are shown, so the lines show current propagation.
Lines are drawn between countries, not exact locations. The same filters as on
the [DX cluster](#dx-cluster) screen apply. The legend under the map shows the
band colours and how many spots are drawn. Tap **SPOTS ON** to switch the lines
and the legend off (the button then shows **SPOTS OFF**); tap again to show them.

Spots need the DX cluster connected. If it is not, the line under the legend
shows the cluster state instead.

The clock must be set from the internet for the shading to be right. Until it
is, the text next to the title says **clock not synced yet**.

## Propagation map

Experimental, from firmware 0.8.6. Tap **PROPAGATION** on the main screen or on
the grayline map.

<figure markdown>
  ![World map coloured by MUF from blue to red, with the grayline, the sun, a house at the own grid square, solar indices and the MHz colour bar](../assets/images/propagation-map.webp){ loading=lazy }
  <figcaption>Propagation map for the current UTC hour.</figcaption>
</figure>

The colours show the **MUF** (maximum usable frequency) for a 3000 km path: the
highest frequency the ionosphere is expected to reflect at that place. They are
the same colours as in HamClock, from 0 to 35 MHz; higher values are red too.

**How to read it:** look at the colour about halfway between you and the station
you want to work. A band works best a little below the MUF there. For example,
orange to red (28 MHz and up) is good for 10 m. Dark blue (8 MHz) leaves only
the low bands.

| On the map | Meaning |
|---|---|
| Solid white line | The grayline: sunrise and sunset. |
| Dashed white line | The end of twilight. |
| Sun | Where the sun is overhead. |
| House | Your [grid square](#station). |
| **SFI** | Solar flux index. Higher usually means better conditions on the high bands. |
| **A**, **K** | Geomagnetic activity: A for the day before, K for the last 3 hours. Low is good. The text turns amber from K 5 (geomagnetic storm). |

The text next to the title shows the UTC hour of the map, the sunspot number
(**SSN**) and how long ago the map was updated.

The map is a forecast for a typical day of the month, calculated from the
sunspot number. SFI, A and K are measured values for information; they do not
change the colours. Sporadic-E openings, common on 10 m and 6 m, are not shown.

**Updates:** with a licence or during the trial, the HUD gets a new map every
hour. Otherwise it gets one map after each power-on. Without internet, the last
map stays on the screen with its age.

!!! warning "Experimental, provided as is"
    The propagation map needs the HelixRF server and outside data sources. It
    may be wrong or late, change, or stop working at any time, and comes without
    any warranty. The other functions of the HUD do not depend on it.

Sources: VOACAP (NTIA/ITS) for the map; NOAA Space Weather Prediction Center for
the sunspot number, solar flux, A and K index.

## Settings

Tap **SETTINGS** on the main screen. The tabs are on the left. **Info** opens the
[Info screen](#info-screen) and **HUD** goes back to the main screen. Settings
are saved in the HUD and kept after power-off.

| Tab | Use it to |
|---|---|
| **WiFi** | Connect to your WiFi, by typing on the HUD or with **Setup with phone**, and **Forget network**. See [Getting started](../getting-started.md#3-connect-to-wifi). |
| **LAN** | Network cable settings, on the Guition JC1060P470C_I_W_Y (from 0.8.8) and JC1060F570C_I_W_Y (from 0.8.9) only. Grey on the other displays. See [Setup](../setup/index.md#network-cable-lan). |
| **Station** | Set your own call sign, your grid square, the web interface PIN and install statistics. |
| **Radio** | Choose the radio and set up the network radio server. See [Setup](../setup/index.md). |
| **Display** | Backlight, scope colours, meter face, touch calibration. |
| **Propagation** | Switch the [propagation map](#propagation-map) on or off and see its state (from 0.8.6). |
| **Licence** | Activate a licence or start the trial. See [Getting started](../getting-started.md#4-activate-your-licence). |
| **Status** | Check WiFi, USB, CI-V and firmware. See [Troubleshooting](../setup/index.md#troubleshooting). |

### Station

<figure markdown>
  ![Settings Station tab with the own call sign and grid square fields, the web interface PIN keypad and the install statistics switch](../assets/images/settings-station.webp){ loading=lazy }
  <figcaption>Settings → Station. The grid square is blurred in this picture.</figcaption>
</figure>

**Own callsign:** type your call sign and tap **Save**. Allowed characters are
A–Z, 0–9 and `/`. FT8 and FT4 messages with your call sign are highlighted, and
so are [DX cluster](#dx-cluster) spots of your call sign. The DX cluster also
logs in with this call sign.

**Grid square** (from 0.8.6): type your Maidenhead locator with 4 or 6
characters, for example `FN31` or `FN31pr`, and tap **Save**. It places the house
on the [propagation map](#propagation-map) and the
[grayline map](#grayline-map). It stays in the HUD and is not sent to HelixRF.

**Web interface PIN:** protects the [web interface](#web-interface) from other
people on your network. Type 4 digits on the keypad and tap **Save**; the
display then shows **set**. To turn the protection off, tap **C**, then
**Save**. Without a PIN the web interface is open to everyone on your network.
The PIN guards the live view, tuning, mode and band changes, settings and
firmware updates. The network radio server (wfview) has its own user name and
password.

**Install statistics:** when on, the HUD sends its Device ID, model, firmware
version and licence state to helixrf.com once after each start, so HelixRF
knows how many HUDs are in use. Nothing else is sent. Switch it off to stop
this; it is on from the factory. From 0.8.6 it is sent over an encrypted (HTTPS)
connection.

### Display

<figure markdown>
  ![Settings Display tab with backlight, scope colours, waterfall intensity, zoom, start-up face and peak hold](../assets/images/settings-display.webp){ loading=lazy }
  <figcaption>Settings → Display.</figcaption>
</figure>

| Setting | What it does |
|---|---|
| **Backlight** | Screen brightness. |
| **Calibrate touch** | Starts the [touch calibration](#touch-calibration). Only on displays that need it, for example the JC8012P4A1C. |
| **Spectrum fill colour** | Colour under the spectrum trace: Blue, Cyan, Green, Amber, Orange, Red, Purple or Grey. |
| **Spectrum outline colour** | Colour of the trace line: Grey, Light, White, Cyan, Green, Yellow, Orange, or Off. |
| **Waterfall intensity** | Higher makes weak signals brighter in the waterfall. 50 % is neutral. |
| **Spectrum zoom** | ×1.0 to ×4.0. A taller trace makes small signals stand out. |
| **Main screen face at start-up** | Bars, Analog or Vintage meter. |
| **Spectrum peak hold** | Off, Short (1 s) or Long (3 s). |
| **Reset to default** | Puts the scope settings back to the factory values. |

### Propagation

From firmware 0.8.6.

<figure markdown>
  ![Settings Propagation tab with the on/off switch, map and solar data status, sources and the Open map button](../assets/images/settings-propagation.webp){ loading=lazy }
  <figcaption>Settings → Propagation. The grid square is blurred in this picture.</figcaption>
</figure>

**Get the propagation map from the HelixRF server:** switch it off if you do not
want the map. The HUD then does not contact the map server, and the
**PROPAGATION** buttons disappear. The setting is also on the web
[Settings](#settings_1) page.

| Line | Shows |
|---|---|
| **Map** | The hour of the map, the sunspot number and when it was updated. |
| **Solar data** | SFI, A and K index, and when NOAA issued them. |
| **Updates** | How often the HUD gets a new map, or what is wrong. |
| **Home** | Your grid square from the Station tab. |

To get the map, the HUD sends its Device ID and its licence code or a trial
signature to the HelixRF server over an encrypted connection.

### Touch calibration

Only on displays with a **Calibrate touch** button, for example the JC8012P4A1C.
Touch works out of the box. If touches land in the wrong place, calibrate:

1. Tap **Settings → Display → Calibrate touch**, or open
   `http://helixrf-hud.local/calibrate` in a browser.
2. A cross appears in each corner in turn. Tap and hold the centre of the cross
   briefly, four times.

If nothing is touched for 45 seconds, the calibration is cancelled and the old
settings stay.

<figure markdown>
  ![Touch calibration screen with a cross in the top-left corner](../assets/images/touch-calibration.webp){ loading=lazy }
  <figcaption>Touch calibration, first of four points.</figcaption>
</figure>

### Status

<figure markdown>
  ![Settings Status tab](../assets/images/settings-status.webp){ loading=lazy }
  <figcaption>Settings → Status.</figcaption>
</figure>

| Section | Shows |
|---|---|
| WiFi | Connection, IP address, gateway, signal (RSSI), channel, MAC address, and whether the clock is synchronised (**NTP synced**). |
| USB host | The USB devices found. An IC-7300 shows two: the CP2102 USB-to-UART bridge (CI-V) and the USB Audio CODEC. |
| CI-V | Link state, radio address, baud rate, frequency, mode and meter values, frame counters and **USB resets** (automatic reconnects). |
| Firmware | Version, uptime, reason for the last restart, and free memory. |

## Info screen

Tap **Info** in Settings.

<figure markdown>
  ![Info screen with firmware version, Device ID, web addresses and third-party notices](../assets/images/info-screen.webp){ loading=lazy }
  <figcaption>Info screen. The Device ID is blurred in this picture.</figcaption>
</figure>

It shows the firmware version, the display model it is made for, the Device ID and licence state, the web interface
addresses, and the third-party software notices. Tap **Settings** to go back.

## Web interface

Open **http://helixrf-hud.local/** (or the HUD's IP address) in a browser on the
same network. The menu at the top has **Live**, **Home**, **Settings**,
**Licence**, **Info** and **Firmware**.

If a [web interface PIN](#station) is set, a login page with a number pad comes
first. Type the PIN with the pad, the keyboard, a mouse or a TV remote; it logs
in after the fourth digit. The browser stays logged in for 7 days of use. After
5 wrong PINs, the login is locked for 30 seconds.

### Live

<figure markdown>
  ![Web Live page mirroring the HUD with the Vintage meter, frequency, chips and spectrum scope](../assets/images/web-live.webp){ loading=lazy }
  <figcaption>Live page in a desktop browser.</figcaption>
</figure>

The Live page mirrors the main screen in your browser, and you can work it the
same way:

- Tap or click the spectrum or waterfall to tune.
- Click the frequency for the band panel, and the mode for the mode panel.
- Click **P.AMP**, **ATT**, **AGC**, **NB** or **NR** to switch them.
- **Bars**, **Analog** and **Vintage** choose the meter face in the browser.
- **Setup** opens the other web pages.

The status text next to **Setup** shows **radio connected**, or
**HUD offline - reconnecting...** when the link drops. Up to two browsers can
show the Live page at the same time. Needs a licence or the trial; without one
it runs for 2 minutes after each power-on.

<figure markdown>
  ![Web Live page with the Bars meter face](../assets/images/web-live-bars.webp){ loading=lazy }
  <figcaption>Live page with the Bars face.</figcaption>
</figure>

<figure markdown>
  ![Web Live page with the band panel open](../assets/images/web-live-band.webp){ loading=lazy }
  <figcaption>Band panel in the browser.</figcaption>
</figure>

The page also works on a phone or tablet; on a narrow screen the parts stack
vertically.

### Home

<figure markdown>
  ![Web Home page with radio frequency, mode and CI-V status, and device details](../assets/images/web-home.webp){ loading=lazy }
  <figcaption>Home page. The Device ID is blurred in this picture.</figcaption>
</figure>

**Radio** shows the frequency, mode, filter, receive or transmit, and whether
CI-V is working. **Device** shows the firmware version, WiFi, call sign and grid square,
Device ID with the licence state, and uptime.

### Settings

<figure markdown>
  ![Web Settings page with Station, Propagation, Radio, Network radio server and WiFi sections](../assets/images/web-settings.webp){ loading=lazy }
  <figcaption>Settings page in the web interface.</figcaption>
</figure>

The same settings as on the screen, in five sections: **Station**,
**Propagation**, **Radio**, **Network radio server** and **WiFi**. Change what you need and click **Save**
at the bottom. Leave a password field empty to keep the current password.

### Licence, Info and Firmware

- **Licence**: Device ID, status, and the activation code field. See
  [Getting started](../getting-started.md#4-activate-your-licence).
- **Info**: firmware version, Device ID and the open-source licences.
- **Firmware**: install a new firmware file. See
  [Getting started](../getting-started.md#5-update-the-firmware).

<figure markdown>
  ![Web Info page with firmware version and Device ID](../assets/images/web-info.webp){ loading=lazy }
  <figcaption>Info page (top). The Device ID is blurred in this picture.</figcaption>
</figure>

## Keyboard shortcuts

In the web interface, while the frequency keypad is open:

| Key | Does |
|---|---|
| <kbd>0</kbd> to <kbd>9</kbd>, <kbd>.</kbd> | Type the frequency. |
| <kbd>Enter</kbd> | Tune (**ENT**). |
| <kbd>Backspace</kbd> | Delete one digit. |
| <kbd>Delete</kbd> | Clear the entry (**CE**). |
| <kbd>Esc</kbd> | Close the panel. |
