# Setup

## Supported radios

The HUD talks to Icom radios over CI-V on the radio's USB port. The list of
supported radios is in the [product description](https://helixrf.com/product/helixrf-hud-raspberry-pi/);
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

1. Connect the radio's USB port to a USB port on the Raspberry Pi. Any port
   works. No driver is needed; the HUD finds the radio by itself.
2. Switch the radio on.
3. On the HUD, click **SETTINGS** and open the **Radio** tab.
4. Choose the **Brand** and **Radio model**.
5. Check the **CI-V address** and **USB baud**. They must match the radio's menu
   (see below).
6. Click **Apply**.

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

The HUD has a built-in demo: a tour of all screens with simulated signals (SSB,
FT8, CW, RTTY and DX spots). It needs no radio, no network and no licence. A
new HUD starts with it.

- **Try the screens yourself:** click anywhere. The tour pauses and goes on
  60 seconds after your last click (5 minutes in Settings).
- **Leave the demo:** choose your **Brand** and **Radio model** in
  **Settings → Radio** and click **Apply**.
- **Show it again:** choose **Demo** as the brand and click **Apply**.

<figure markdown>
  ![Main screen running the demo radio: simulated SSB signals on 20 m and an orange DEMO label at the bottom left](../assets/images/demo-radio.webp){ loading=lazy }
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

## Monitors

Any HDMI monitor or TV works. The HUD has screen layouts for 1024 × 600,
1280 × 800 and 1920 × 1080. It reads the monitor's size at start and picks the
layout that fills the screen best; on other sizes the picture is scaled, with
black bars where the shape does not match.

- **Change the monitor:** plug in the new one. The HUD restarts by itself with
  the right layout, in a few seconds.
- **No monitor at start:** the HUD waits for one. The web interface and the
  network radio server work in the meantime.
- **Brightness:** a monitor's backlight cannot be set from the Raspberry Pi.
  **Settings → Display → Backlight** darkens the picture instead; use the
  monitor's own buttons for the backlight.
- **Edges cut off on a TV:** switch off overscan in the TV's picture menu (it
  may be called *Just scan*, *Screen fit* or *1:1*).

## Network cable (LAN)

The Raspberry Pi's network socket works next to WiFi; both can be connected at
the same time. Plug a cable from the socket to your router. The HUD gets an
address from the router by itself.

<figure markdown>
  ![Settings LAN tab with the IPv4 address choice, IP address, subnet mask, gateway and DNS server fields and a Save button](../assets/images/settings-lan.webp){ loading=lazy }
  <figcaption>Settings → LAN, here without a cable.</figcaption>
</figure>

The **LAN** tab shows the state at the top: **No cable connected**, or the
address the cable has. Under it:

| Setting | What it does |
|---|---|
| **IPv4 address** | **Automatic (DHCP)**: the router gives the address (normal). **Manual**: you type the address yourself. |
| **IP address**, **Subnet mask**, **Gateway (router)**, **DNS server** | Only for **Manual**. With **Automatic**, they show what the router gave. |

Click **Save** to use the setting. The same settings are on the web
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
3. Click **Save**. The line below shows **Waiting for a client at** the HUD's
   address, port 50001.
4. In wfview, set **Radio Connection** to **Network**, **Hostname** to
   `helixrf-hudlan.local` (cable) or `helixrf-hud.local` (WiFi), or the HUD's IP
   address, **Control Port** to `50001`, the same username and password, and the
   codec to **LPCM** or **uLaw**.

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

Open **Settings → Status** to see what the HUD sees: WiFi, the network cable,
the USB devices found, the CI-V link and the software version.

<figure markdown>
  ![Settings Status tab with WiFi, USB devices, CI-V and version details](../assets/images/settings-status.webp){ loading=lazy }
  <figcaption>Settings → Status with a working IC-7300: the CI-V bridge, the USB audio codec and the mouse are listed, and CI-V shows "radio OK".</figcaption>
</figure>

| Symptom | Fix |
|---|---|
| No picture at all | Use the **HDMI 0** port, next to the power socket. Switch the monitor to the right HDMI input. Check that the SD card was written with **Use custom** and without OS customisation ([Getting started](../getting-started.md#2-write-the-sd-card)). |
| Rainbow square or nothing after the Raspberry Pi logo | The SD card is not readable. Write it again, or try another card. |
| The screen changes by itself and shows **DEMO** | The [demo radio](#demo-radio) is selected. Choose your radio in **Settings → Radio** and click **Apply**. |
| The mouse does not move the pointer | Plug the mouse into another USB port. A wireless mouse needs its receiver plugged in before power-on or a few seconds to be found. |
| USB icon red, no radio listed in **Settings → Status** | Check the cable and that the radio is on. Try another USB port or cable. |
| The radio is listed, but CI-V shows no reply | Check **USB baud** and **CI-V address** match the radio's menu. Set **CI-V Transceive** to **ON**. |
| Frequency shows but no spectrum scope | Set **CI-V USB Baud Rate** to 115200 (or Auto) on the radio and **USB baud** to 115200 on the HUD. |
| Decode page shows no audio | The radio's USB audio codec must be listed in **Settings → Status**. |
| FT8 / FT4 decodes nothing | The clock must be right: FT8 needs UTC within about a second. The HUD sets its clock from the internet, so it needs a network. |
| The radio's USB drops while a PC is also connected to the radio or the Raspberry Pi | This is a ground loop between the PC and the radio. Unplug the PC, or use a USB isolator. The HUD reconnects to the radio by itself and counts the drops as **USB resets** on the Status tab. |
| WiFi finds no networks, or not your router | Check the [WiFi country](../getting-started.md#wifi-country). With **Other**, high 5 GHz channels are not used. |
| The setup page does not open on the phone (Setup with phone) | Make sure the phone is on the `HelixRF-…` hotspot, then scan the right QR code or open **http://192.168.4.1/**. If the phone warns that the hotspot has no internet, choose to stay connected. |
| `helixrf-hud.local` does not open | Use the IP address from **Settings → WiFi** (or **LAN**) instead. Some computers and phones do not support `.local` names. |
| The LAN tab shows **No cable connected** with a cable in | Check that the socket's lights are on, and try another cable or router port. |
| No **PROPAGATION** button | The map is switched off in **Settings → Propagation**. |
| The propagation map is old or missing | The HUD needs a network with internet. **Settings → Propagation** shows the state on the **Updates** line. Without a licence or the trial, the map is loaded once after each power-on. |
| wfview cannot log in | Check the username and password in **Settings → Radio**, that **Server on** is set, and that the HUD has a licence or a running trial. |
| The Raspberry Pi restarts or the lightning symbol shows | The power supply is too weak. Use the official supply for your model. |

## Getting help

Still stuck? Every HelixRF product includes
[free remote support](https://helixrf.com/remote-support/). You can also use the
[contact page](https://helixrf.com/contact/), email
[s21rc@helixrf.com](mailto:s21rc@helixrf.com) or message us on
:fontawesome-brands-whatsapp: [WhatsApp +880 1794-084029](https://wa.me/8801794084029). Tell us your Device ID, the
Raspberry Pi model, the HUD version (**Settings → Info**) and your radio model.
