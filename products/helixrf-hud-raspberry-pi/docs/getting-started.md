# Getting started

Six steps take you from a new Raspberry Pi to a working HUD: write the SD card,
connect everything, power up, go online, activate your licence and connect your
radio.

## 1. Download the image

The HUD comes as one SD card image for all supported Raspberry Pi models:

`helixrf-hud-v<version>-RaspberryPi.img.xz`

Download it from
[GitHub → Helixrf/radio_hud_pi → Releases](https://github.com/Helixrf/radio_hud_pi/releases/latest): open the latest release
and look under **Assets**. The image is free to download; the premium features
need a licence ([step 5](#5-activate-your-licence)).

[Download the latest image](https://github.com/Helixrf/radio_hud_pi/releases/latest){ .md-button .md-button--primary }

## 2. Write the SD card

Use **Raspberry Pi Imager**, free from
[raspberrypi.com/software](https://www.raspberrypi.com/software/), on Windows,
macOS or Linux.

1. Put the microSD card in your PC's card reader.
2. Open Raspberry Pi Imager.
3. **Device**: choose your Raspberry Pi model.
4. **Operating system**: scroll to the bottom and choose **Use custom**. Pick
   the `.img.xz` file you downloaded. You do not need to unpack it.
5. **Storage**: choose the microSD card. Check that it is the card and not
   another drive: everything on it is erased.
6. Click **Next**. When the Imager asks whether to apply OS customisation
   settings, choose **No**. The HUD sets up WiFi, the country and everything
   else itself.
7. Confirm with **Yes** and wait until the Imager has written and verified the
   card. Take the card out.

!!! warning "Do not use OS customisation"
    User name, WiFi and SSH settings from the Imager are not used by the HUD
    and can stop it from starting. If you applied them by mistake, write the
    card again and choose **No**.

## 3. Connect and power up

<figure markdown>
  ![Wiring diagram: the radio's USB-B port to a USB 2.0 port of the Raspberry Pi 4B, the mouse to a USB 3.0 port, a network cable from the Ethernet socket to the router, the monitor on the micro-HDMI 0 port, and the USB-C power supply; WiFi as the wireless alternative to the cable](assets/images/wiring-diagram.svg){ loading=lazy }
  <figcaption>How everything connects. The network cable (W3) is optional when you use WiFi.</figcaption>
</figure>

1. Put the microSD card in the Raspberry Pi.
2. Connect the monitor to the **HDMI 0** port, the micro-HDMI port next to the
   USB-C power socket.
3. Connect the USB mouse to any USB port.
4. Connect the radio's USB cable to another USB port (see [Setup](setup/index.md)).
5. Switch the monitor on, then connect the power supply to the Raspberry Pi.

Starting can take up to a minute. A
**Starting...** screen with a turning circle shows that the HUD is on its way.

<figure markdown>
  ![Loading screen with the HelixRF logo, a turning circle and the text Starting...](assets/images/loading-screen.webp){ loading=lazy }
  <figcaption>The loading screen while the Raspberry Pi starts.</figcaption>
</figure>

A new HUD starts with the [demo radio](setup/index.md#demo-radio): a tour of all
screens with simulated signals. It runs until you choose your own radio. Click
anywhere to pause the tour while you set up the HUD.

!!! tip "Working with the mouse"
    Everything this manual says to **tap**, you **click**. To swipe, for
    example between the [meter faces](using/index.md#meter-faces), hold the left
    mouse button and drag. Text fields open the on-screen keyboard.

## 4. Connect to the network

The web interface, updates, the clock, the DX cluster and the propagation map
need a network with internet. The display and radio control work without it.

Use WiFi, a network cable, or both. With a cable, plug it into the Raspberry
Pi's network socket: it connects by itself (see
[Network cable](setup/index.md#network-cable-lan)). For WiFi, read on.

<figure markdown>
  ![Settings WiFi tab with network name, password, Scan button, Setup with phone and Forget network buttons, the WiFi country and a QR code for the web interface](assets/images/settings-wifi.webp){ loading=lazy }
  <figcaption>Settings → WiFi. The QR code on the right opens the web interface on your phone.</figcaption>
</figure>

On the main screen, click **SETTINGS** (bottom right) and open the **WiFi** tab.

### WiFi country

Each country has its own rules for WiFi channels, so the HUD needs to know where
it is. Check the **WiFi country** at the bottom of the WiFi tab. The HUD guesses
it from your call sign once you set one in **Settings → Station**; until you
confirm it, the tab shows **Please check**. Choose your country from the list.

If your country is not in the list, choose **Other (channels allowed
everywhere)**. WiFi then uses only the channels allowed in every country, so a
router on a high 5 GHz channel may not be found.

### With your phone (no typing on the HUD)

<figure markdown>
  ![Set up WiFi with your phone: a QR code to join the setup hotspot, a QR code to open the setup page, the status line and the countdown](assets/images/wifi-phone-setup.webp){ loading=lazy }
  <figcaption>Setup with phone. Left: join the HUD's setup hotspot. Right: open the setup page.</figcaption>
</figure>

1. Click **Setup with phone**. The HUD shows two QR codes.
2. Scan the **left** QR code with your phone's camera and join the network it
   offers. This is the HUD's own setup hotspot, named `HelixRF-` and four
   digits. Its name and password are also shown under the code if you prefer
   to type them.
3. The setup page opens on the phone by itself. If it does not, scan the
   **right** QR code, or open **http://192.168.4.1/** in the phone's browser.
4. Tap your network in the list and type its password. For a hidden network,
   type its name in **Network name**. Check the **WiFi country**. Tap **Connect**.
5. Watch the HUD: it shows **Connecting to** your network and then
   **Connected to** it. The phone leaves the setup hotspot by itself; you can
   close the page.

If the HUD shows **Could not join** (for example *wrong password*), click
**Retry** and start again from step 2: each try uses a new hotspot password.
Click **Cancel** at any time to stop; the HUD then rejoins the network it had
before. The setup hotspot closes by itself after 10 minutes.

### On the HUD

1. Click **Scan**, then pick your network from the list. Or type the name in
   **Network (SSID)**.
2. Type the **Password** on the on-screen keyboard.
3. Click **Save & Connect**.

### When it is connected

The tab shows **Connected to** your network and the signal strength in dBm.
The WiFi icon at the top of the main screen turns green.

To open the web interface, scan the QR code on the right of the WiFi tab with
your phone, or type **http://helixrf-hud.local/** in a browser on the same
network. If that name does not work on your computer, use the IP address shown
under the QR code.

To disconnect the HUD and erase its saved network, click **Forget network** and
confirm with **Forget**. The HUD stays off WiFi, also after a restart, until
you set up WiFi again.

## 5. Activate your licence

The HUD has a **Device ID** made from the Raspberry Pi's serial number, in the
form `XXXXX-XXXXX`. Your licence key is an **activation code** (108 characters)
made for that Device ID, so it works on that Raspberry Pi only.

Your unique licence key is emailed within 72 hours of successful payment.
Payment and invoicing are handled by our Merchant of Record, Paddle.com Market Ltd.
Nothing is shipped.

<figure markdown>
  ![Settings Licence tab with the Device ID, status, activation code field and Activate button](assets/images/settings-licence.webp){ loading=lazy }
  <figcaption>Settings → Licence. The Device ID is blurred in this picture.</figcaption>
</figure>

1. Click **SETTINGS**, then the **Licence** tab.
2. Note the **Device ID** and send it to HelixRF: type it in the Device ID
   field at checkout when you order, or email it with your order number to
   [s21rc@helixrf.com](mailto:s21rc@helixrf.com).
3. When the activation code arrives, enter it in the **activation code** field.
   Dashes, spaces and upper or lower case do not matter.
4. Click **Activate**. The status changes to show the licence is active.

Pasting is easier than typing 108 characters: open the web interface on your
PC, go to the **Licence** page, paste the code in **Activation code** and click
**Activate**.

<figure markdown>
  ![Web interface Licence page with Device ID, status and activation code field](assets/images/web-licence.webp){ loading=lazy }
  <figcaption>Licence page in the web interface. The Device ID is blurred in this picture.</figcaption>
</figure>

If the code is not accepted, the HUD shows one of these messages:

| Message | What to do |
|---|---|
| Enter the activation code first. | The field is empty. Type or paste the code. |
| That is not an activation code. It should be 108 letters and digits. | Part of the code is missing or extra characters were added. Copy it again from the email. |
| The code contains a typing error. Please check it character by character. | One character is wrong. Compare the code with the email. |
| This code does not match this device's ID. | The code was made for another Device ID, or it is a code for a HelixRF USB Display HUD. Check the Device ID you sent. |
| The code is valid but could not be saved. Please try again. | Click **Activate** again. If it keeps failing, contact support. |

!!! info "The licence belongs to the Raspberry Pi, not the SD card"
    You can write a new SD card at any time: enter the same activation code
    again and the licence is back. Keep the email with your code. On another
    Raspberry Pi the Device ID is different and the code does not work; ask
    support if you replace a broken Raspberry Pi.

!!! tip "No key after 72 hours?"
    Check your spam folder first, then
    [contact us](https://helixrf.com/contact/) with your order number.

### 14-day trial

You can try all features for 14 days before you buy, with no registration.
On the **Licence** tab (on the screen or in the web interface), click
**Start 14-day trial**. The status then shows the days left.

The trial can be started once. Without a licence or a running trial, decoding
and the web live display each run for 2 minutes after every power-on; the
network radio server is off.

## 6. Connect your radio

Continue with [Setup](setup/index.md).

## Switching off

There is no off button: unplug the Raspberry Pi's power supply. Wait about
10 seconds after you change a setting before you do, so that it is saved.
