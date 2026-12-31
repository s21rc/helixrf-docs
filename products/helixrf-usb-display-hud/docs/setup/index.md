# Setup

## Supported radios

The HUD talks to Icom radios over CI-V on the radio's USB port. The list of
compatible displays and radios is in the
[product description](https://helixrf.com/product/helixrf-external-usb-radio-display-app/);
radios are added gradually.

Choose the brand and model in **Settings → Radio**; the HUD then fills in the
default CI-V address and baud rate for that model. The model list in the app:

| Radio | Connection | Default CI-V address |
|---|---|---|
| Icom IC-7300 | USB (CI-V + audio) | 94h |
| Icom IC-7300MK2 | USB (CI-V + audio) | B6h |
| Icom IC-705 | USB (CI-V + audio) | A4h |
| Icom IC-7610 | USB (CI-V + audio) | 98h |
| Icom IC-9700 | USB (CI-V + audio) | A2h |
| Icom IC-905 | USB (CI-V + audio) | ACh |
| Icom IC-7851 | USB (CI-V + audio) | 8Eh |
| Icom IC-R8600 | USB (CI-V + audio) | 96h |
| Yaesu FT-710 | USB (CAT) | — |
| Kenwood TS-890S | USB (CAT) | — |

!!! note
    A model in this list is not necessarily confirmed compatible; check the
    product description. Yaesu and Kenwood radios are in the list for a later
    update that adds their CAT control.

Decoding uses the radio's USB audio (receive audio), so it needs a radio with a
built-in USB sound card, such as the IC-7300.

## Connect the radio

1. Connect the radio's USB port to the display's **high-speed USB port** with a
   USB cable. Check your display's manual to find which port that is. (Any port
   works for installing the app; only the high-speed port works for the radio.)
2. Switch the radio on. No driver is needed; the HUD finds the radio by itself.
3. On the HUD, tap **SETTINGS** and open the **Radio** tab.
4. Choose the **Brand** and **Radio model**.
5. Check the **CI-V address** and **USB baud**. They must match the radio's menu
   (see below).
6. Tap **Apply**.

The USB icon at the top of the main screen turns green when the radio answers.

<figure markdown>
  ![Settings Radio tab with brand, model, CI-V address, USB baud and the network radio server settings](../assets/images/settings-radio.webp){ loading=lazy }
  <figcaption>Settings → Radio. The bottom of the tab repeats the radio menu settings.</figcaption>
</figure>

| Setting | What it does |
|---|---|
| **Brand** | Icom, Yaesu, Kenwood or Demo. Filters the model list. **Demo** is the [demo radio](#demo-radio). |
| **Radio model** | Sets the default CI-V address and baud rate for that model. |
| **CI-V address** | The radio's CI-V address. Use the model's default unless you changed it in the radio. |
| **USB baud** | Serial speed: 4800 to 115200. Must match the radio's CI-V USB baud rate. |
| **Sync radio clock** | Sets the radio's date and time from the internet each time the radio connects. The HUD keeps the UTC offset set in the radio. If the model cannot do it, the line below the switch says so. |
| **Serial format** (web only) | 8N1 or 8N2, for Yaesu and Kenwood radios. |

## Demo radio

From firmware 0.8.5, the HUD has a built-in demo: a tour of all screens with
simulated signals (SSB, FT8, CW, RTTY and DX spots). It needs no radio, no WiFi
and no licence. A new HUD starts with it.

- **Try the screens yourself:** touch the screen. The tour pauses and goes on
  60 seconds after your last touch (5 minutes in Settings).
- **Leave the demo:** choose your **Brand** and **Radio model** in
  **Settings → Radio** and tap **Apply**.
- **Show it again:** choose **Demo** as the brand and tap **Apply**.

<figure markdown>
  ![Main screen running the demo radio: simulated SSB signals on 20 m and an orange DEMO label above the scope](../assets/images/demo-radio.webp){ loading=lazy }
  <figcaption>The demo radio. All signals are simulated.</figcaption>
</figure>

While the demo runs, **DEMO** is shown on the screen, and the DX cluster
connection and the network radio server are off.

## Radio menu settings

On the IC-7300, open **MENU → SET → Connectors** and set:

| Radio menu item | Setting | Why |
|---|---|---|
| **CI-V → CI-V USB Baud Rate** | The same as **USB baud** on the HUD, or **Auto** | 115200 is needed for the spectrum scope. |
| **CI-V → CI-V Transceive** | **ON** | The radio reports changes made on its front panel. |
| **USB SEND / USB Keying** | **OFF** | Transmit from the network goes over CI-V. |
| **MOD Input → DATA MOD** | **USB** | Transmit audio from the network in the -D modes. Only needed for the network radio server. |

## Network cable (LAN)

Only for the 7-inch Guition JC1060P470C_I_W_Y (from firmware 0.8.8) and
JC1060F570C_I_W_Y (from 0.8.9). The network
socket works next to WiFi; both can be connected at the same time. Plug a cable
from the socket to your router. The HUD gets an address from the router by itself.

<figure markdown>
  ![Settings LAN tab with the IPv4 address choice, IP address, subnet mask, gateway and DNS server fields and a Save button](../assets/images/settings-lan.webp){ loading=lazy }
  <figcaption>Settings → LAN, here without a cable.</figcaption>
</figure>

| Setting | What it does |
|---|---|
| **IPv4 address** | **Automatic (DHCP)**: the router gives the address (normal). **Manual**: you type the address yourself. |
| **IP address**, **Subnet mask**, **Gateway (router)**, **DNS server** | Only for **Manual**. With **Automatic**, they show what the router gave. |

Tap **Save** to use the setting. The same settings are on the web
[Settings](../using/index.md#settings_1) page.

Over the cable, the HUD answers at **http://helixrf-hudlan.local/**, and over
WiFi at **http://helixrf-hud.local/**. With both connected, use the cable name
for wfview: a cable carries the radio's audio more evenly than WiFi.

## Network radio server (wfview)

The HUD can act as a network radio, so you can run wfview or similar LAN-radio
software on a PC without a cable to the radio. It passes the radio's control,
spectrum scope and audio (48 kHz) over your network. Needs a licence or the trial.

1. In **Settings → Radio**, under **Network radio server**, type a **Username**
   and **Password**.
2. Switch **Server on**.
3. Tap **Save**. The line below shows **Waiting for a client at** the HUD's
   address, port 50001.
4. In wfview, set **Radio Connection** to **Network**, **Hostname** to
   `helixrf-hud.local` (or the HUD's IP address), **Control Port** to `50001`,
   the same username and password, and the codec to **LPCM** or **uLaw**.

The HUD uses UDP ports 50001 to 50003.

### Remote transmit

**Allow remote transmit** is off by default. While it is off, transmit (PTT)
requests from the network are refused, so the PC can only listen.

When you switch it on:

- Each transmission is limited to 3 minutes.
- The radio is unkeyed if the network link drops.
- The network icon on the main screen turns red while the network keys the radio.

!!! warning
    Only allow remote transmit when you, or another licensed operator, can watch
    the station. You are responsible for every transmission.

### WSJT-X on the PC

For FT8 and other digital modes with WSJT-X, use the free
[HelixRF Link](../helixrf-link/index.md) program for Windows. It carries the audio,
the frequency and PTT, and you do not need wfview.

With wfview, use its virtual serial port or rigctld for CAT and PTT.

## Troubleshooting

Open **Settings → Status** to see what the HUD sees: WiFi, the USB devices
found, the CI-V link and the firmware.

<figure markdown>
  ![Settings Status tab with WiFi, USB host, CI-V and firmware details](../assets/images/settings-status.webp){ loading=lazy }
  <figcaption>Settings → Status with a working IC-7300: two USB devices (CI-V bridge and USB audio) and "radio OK".</figcaption>
</figure>

| Symptom | Fix |
|---|---|
| The screen changes by itself and shows **DEMO** | The [demo radio](#demo-radio) is selected. Choose your radio in **Settings → Radio** and tap **Apply**. |
| USB icon red, **USB host** shows no devices | Check the cable and that the radio is on. Use the display's high-speed USB port. Try another USB cable. |
| USB devices listed, but no radio (CI-V shows no reply) | Check **USB baud** and **CI-V address** match the radio's menu. Set **CI-V Transceive** to **ON**. |
| Frequency shows but no spectrum scope | Set **CI-V USB Baud Rate** to 115200 (or Auto) on the radio and **USB baud** to 115200 on the HUD. |
| Decode page shows no audio | The radio's USB audio codec must be listed under **USB host** in **Settings → Status**. |
| FT8 / FT4 decodes nothing | The clock must be right: FT8 needs UTC within about a second. The HUD sets its clock from the internet, so it needs WiFi. |
| Display flickers or the radio's USB drops while a PC is also plugged into the HUD | This is a ground loop between the PC and the radio. Unplug the PC, or use a USB isolator. The HUD reconnects to the radio by itself and counts the drops as **USB resets** on the Status tab. |
| The setup page does not open on the phone (Setup with phone) | Make sure the phone is on the `HelixRF-…` hotspot, then scan the right QR code or open **http://192.168.4.1/**. If the phone warns that the hotspot has no internet, choose to stay connected. |
| `helixrf-hud.local` does not open | Use the IP address from **Settings → WiFi** instead. Some computers and phones do not support `.local` names. |
| Touch does not react at all | Remove all power from the display, including the radio's USB cable, for 30 seconds. Then connect it again. |
| No **PROPAGATION** button | The map is switched off in **Settings → Propagation**, or the firmware is older than 0.8.6. |
| The propagation map is old or missing | The HUD needs WiFi with internet. **Settings → Propagation** shows the state on the **Updates** line. Without a licence or the trial, the map is loaded once after each power-on. |
| One tap types the same key several times | On the Guition JC1060P470C_I_W, this is fixed in the 0.8.7 file of 14 December 2026. Download the [latest file](https://github.com/Helixrf/radio_hud/releases/latest) again and install it. |
| Touch is offset | Run **Calibrate touch** in **Settings → Display**. See [Using the app](../using/index.md#display). |
| wfview cannot log in | Check the username and password in **Settings → Radio**, that **Server on** is set, and that the HUD has a licence or a running trial. |

## Getting help

Still stuck? Every HelixRF product includes
[free remote support](https://helixrf.com/remote-support/). You can also use the
[contact page](https://helixrf.com/contact/), email
[s21rc@helixrf.com](mailto:s21rc@helixrf.com) or message us on
:fontawesome-brands-whatsapp: [WhatsApp +880 1794-084029](https://wa.me/8801794084029). Tell us your Device ID, the
display model and firmware version (**Settings → Info**) and your radio model.
