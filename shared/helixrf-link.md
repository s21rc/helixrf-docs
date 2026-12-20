HelixRF Link is a small, free Windows program that connects WSJT-X on your PC to
the HUD over your network. It carries the receive and transmit audio, the
frequency and mode, and PTT. The radio stays connected to the HUD, and the PC
needs no cable to the radio.

[Download HelixLink.exe](https://github.com/Helixrf/helixrf-link/releases/latest/download/HelixLink.exe){ .md-button .md-button--primary }
[All releases](https://github.com/Helixrf/helixrf-link/releases){ .md-button }

<figure markdown>
  ![HelixRF Link while receiving: HUD and WSJT-X connected, 14.074.000 on a blue display](../assets/images/helixrf-link-receive.webp){ loading=lazy }
  <figcaption>HelixRF Link while receiving, with the HUD and WSJT-X connected.</figcaption>
</figure>

## What you need

- A licence or the running trial on the HUD. HelixRF Link is free, but it uses
  the HUD's [network radio server](../setup/index.md#network-radio-server-wfview),
  which needs one of them.
- A PC with Windows 11, or Windows 10 version 1903 or newer, on the same network
- [WSJT-X](https://wsjt.sourceforge.io/wsjtx.html)
- A virtual audio cable, such as [VB-Cable](https://vb-audio.com/Cable/). One
  cable is enough for both directions.

## 1. Set up the HUD

1. Open **Settings → Radio** on the HUD.
2. Under **Network radio server**, type a **Username** and **Password**.
3. Switch **Server on**.
4. To transmit from WSJT-X, also switch on **Allow remote transmit**. Read
   [Remote transmit](../setup/index.md#remote-transmit) first.
5. Select **Save**.

## 2. Connect HelixRF Link

<figure markdown>
  ![HelixRF Link before connecting, with the address, login, audio and CAT port fields](../assets/images/helixrf-link-setup.webp){ loading=lazy }
  <figcaption>The settings are shown while HelixRF Link is not connected.</figcaption>
</figure>

1. Install VB-Cable and restart the PC if its installer asks for it.
2. Close any other program that uses the HUD's network radio server, such as
   wfview. The HUD accepts one program at a time.
3. Start `HelixLink.exe`. There is no installer.
4. Fill in the fields:

    | Field | Value |
    |---|---|
    | **HUD address** | `helixrf-hud.local` over WiFi, `helixrf-hudlan.local` over a network cable, or the HUD's IP address |
    | **Username**, **Password** | The same as on the HUD |
    | **Receive audio to** | **CABLE Input** |
    | **Transmit audio from** | **CABLE Output** |
    | **CAT port** | `4532` |

5. Press **Connect**. The HUD symbol turns green and shows your radio model.

HelixRF Link remembers the settings and connects by itself the next time. The
password is stored encrypted for your Windows user. Minimise the window to move
it next to the clock.

!!! note "Windows protected your PC"
    Windows may show this message the first time, because the file has no paid
    signing certificate. Make sure you downloaded it from the link above, then
    choose **More info → Run anyway**.

## 3. Set up WSJT-X

Open **File → Settings** in WSJT-X.

On the **Radio** tab:

| Setting | Value |
|---|---|
| **Rig** | Hamlib NET rigctl |
| **Network Server** | `127.0.0.1:4532` (the CAT port of HelixRF Link) |
| **PTT Method** | CAT |
| **Mode** | Data/Pkt |
| **Split Operation** | None or Fake It |

On the **Audio** tab:

| Setting | Value |
|---|---|
| **Input** | CABLE Output, Mono |
| **Output** | CABLE Input, Mono |

Press **Test CAT**. The button turns green, and so does the WSJT-X symbol in
HelixRF Link.

## 4. Transmit

<figure markdown>
  ![HelixRF Link while transmitting: the display is red and shows TX](../assets/images/helixrf-link-transmit.webp){ loading=lazy }
  <figcaption>The display turns red while the radio transmits.</figcaption>
</figure>

1. On the radio, set **DATA MOD** to **USB**, so that it transmits the audio from
   its USB port in data mode.
2. Start with low power or a dummy load.
3. Press **Tune** in WSJT-X and lower the **Pwr** slider until the radio's ALC
   meter hardly moves.

The radio goes back to receive when WSJT-X disconnects or HelixRF Link closes.
The HUD also ends a transmission after 3 minutes or when the network link drops.

## If something does not work

| Symptom | Fix |
|---|---|
| "No answer from the HUD" | Check that **Server on** is set and that the HUD has a licence or a running trial. The server also stays off while the demo radio is selected. |
| "HUD address not found" | Use the IP address shown on the HUD instead of the `.local` name. |
| "Wrong username or password" | Press **Disconnect**, type them again as on the HUD, then press **Connect**. |
| "Close the other app using the radio network services/ports" | Close wfview. HelixRF Link then connects by itself. |
| "Transmit refused" | Switch on **Allow remote transmit** on the HUD. |
| "Port 4532 is used by another program" | Press **Disconnect**, choose another **CAT port**, and use the same number in WSJT-X. |
| WSJT-X shows no signals | Check the **Audio** tab in WSJT-X: the input is **CABLE Output**. |
| WSJT-X shows signals but decodes nothing | The PC's clock must be right within about a second. |
| The radio transmits without power | Set the radio's **DATA MOD** to **USB**, and check that the output in WSJT-X is **CABLE Input**. |
| The sound stutters | See the numbers below. A network cable on the HUD or the PC helps most. |

The line under the frequency counts audio problems since you connected:

- **lost:** packets that never arrived. The WiFi is weak or busy.
- **gaps:** the sound ran dry. The network stopped for a moment.
- **dropped:** too much sound arrived at once, after a pause in the network.
