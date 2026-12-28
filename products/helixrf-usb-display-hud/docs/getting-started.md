# Getting started

Five steps take you from a new display to a working HUD: download the app,
install it on the display, connect to WiFi, activate your licence and connect
your radio.

## 1. Download

The app is one firmware file (`.bin`). Download the file for your display from
[GitHub → Helixrf/radio_hud → Releases](https://github.com/Helixrf/radio_hud/releases/latest):
open the latest release and look under **Assets**.

[Download the latest firmware](https://github.com/Helixrf/radio_hud/releases/latest){ .md-button .md-button--primary }

### Which file?

There is one file for each display model and chip revision. The name tells you
which is which:

`helixrf-hud-v<version>-<display>-<chip>.bin`

| Part of the name | Choose |
|---|---|
| `<display>` | The name for your display from the table below. |
| `<chip>` | `chipv1` for an ESP32-P4 chip of silicon revision v1.x, `chipv3` for revision v3.1 or later. `s31` for the Guition JC1060F570C_I_W_Y, which has an ESP32-S31 chip: there is only this one file for it. |

| Your display | `<display>` in the file name |
|---|---|
| Guition JC8012P4A1C, 10.1-inch | `JC8012P4A1C` |
| Guition JC1060P470C_I_W_Y, 7-inch | `JC1060P470C` |
| Guition JC1060P470C_I_W (no **Y** at the end), 7-inch | `JC1060P470C_I_W` (from 0.8.7) |
| Waveshare ESP32-P4-WIFI6-Touch-LCD-7B, 7-inch | `WS-LCD-7B` (from 0.8.7) |
| Guition JC1060F570C_I_W_Y, 7-inch (ESP32-S31 chip) | `JC1060F570C_I_W_Y` (from 0.8.9) |

!!! warning "Guition displays with almost the same name"
    The JC1060P470C_I_W_Y, the JC1060P470C_I_W and the JC1060F570C_I_W_Y are
    different inside and need different files. Check the full model number before you download. With the
    wrong file the screen may stay dark; install the right file over USB to fix
    it.

!!! note "Waveshare display: the picture is turned by 180°"
    The app is made for mounting this display upside down. There is no setting
    to turn the picture yet.

An ESP32-P4 display can be sold with either chip revision. To find yours,
connect the display to your PC with a USB cable, open the
[HelixRF web flasher](https://helixrf.com/tools/esp-flasher/) in Chrome or Edge
and click **Connect**. The flasher shows the **Silicon revision**.

!!! warning "Use the file for your display and chip"
    The app does not start from a file for the other chip revision, and the
    screen does not work with a file for another display. If that happens,
    install the right file over USB.

The same file is used for the first install over USB and for updates over WiFi.
To check the download, see [Firmware → Files](firmware/index.md#files).

## 2. Install

Use the [HelixRF web flasher](https://helixrf.com/tools/esp-flasher/). Espressif's
own flashing tools work too, if they support your display's chip (ESP32-P4 and its
[chip revision](#which-file), or ESP32-S31).

1. Connect the display to your PC with a USB cable. Any USB port on the display
   works for this first install.
2. Open the web flasher in **Chrome** or **Edge**. Other browsers cannot
   reach a serial port.
3. Click **Connect**. When the browser asks, pick the display's serial port and
   allow access.
4. Check that **Silicon revision** matches your file: v1.x for `chipv1`, v3.1 or
   later for `chipv3`. The JC1060F570C_I_W_Y shows the chip **ESP32-S31** and
   takes the `s31` file.
5. Choose the `.bin` file you downloaded and set the flash address to **0x0**.
6. Confirm that the file is for this display, click **Flash firmware** and wait
   until the flasher reports it is done.
7. Unplug the USB cable and power the display again. The HelixRF logo appears,
   then the main screen.

A new HUD starts with the [demo radio](setup/index.md#demo-radio): a tour of all
screens with simulated signals. It runs until you choose your own radio. Touch
the screen to pause the tour while you set up the HUD.

??? note "Command-line install with esptool"
    With Espressif's esptool:

    ```
    esptool.py --chip esp32p4 write_flash 0x0 helixrf-hud-v<version>-<display>-<chip>.bin
    ```

    `esptool.py chip_id` shows the chip revision, for example
    `ESP32-P4 (revision v1.3)`.

    The JC1060F570C_I_W_Y (ESP32-S31) needs esptool 5.7 or later:

    ```
    esptool --chip esp32s31 write-flash 0x0 helixrf-hud-v<version>-JC1060F570C_I_W_Y-s31.bin
    ```

    Add `-p COMx` (Windows) or `-p /dev/ttyUSBx` (Linux) if more than one serial
    port is connected.

!!! tip "Display does not connect?"
    Put the display in download mode as its manual describes (on most ESP32
    boards: hold **BOOT**, press and release **RESET**, then release **BOOT**),
    and click **Connect** again.

Once the HUD is running and on your WiFi, later versions are installed from the
web interface. See [Update the firmware](#5-update-the-firmware).

## 3. Connect to WiFi

The web interface, firmware updates and the network radio server need WiFi.
The display and radio control work without it.

<figure markdown>
  ![Settings WiFi tab with network name, password, Scan button, the Setup with phone and Forget network buttons, and a QR code for the web interface](assets/images/settings-wifi.webp){ loading=lazy }
  <figcaption>Settings → WiFi. The QR code on the right opens the web interface on your phone.</figcaption>
</figure>

On the main screen, tap **SETTINGS** (bottom right) and open the **WiFi** tab.
There are two ways to connect.

### With your phone (no typing on the HUD)

<figure markdown>
  ![Set up WiFi with your phone: a QR code to join the setup hotspot, a QR code to open the setup page, the status line and the countdown](assets/images/wifi-phone-setup.webp){ loading=lazy }
  <figcaption>Setup with phone. Left: join the HUD's setup hotspot. Right: open the setup page.</figcaption>
</figure>

1. Tap **Setup with phone**. The HUD shows two QR codes.
2. Scan the **left** QR code with your phone's camera and join the network it
   offers. This is the HUD's own setup hotspot, named `HelixRF-` and four
   digits. Its name and password are also shown under the code if you prefer
   to type them.
3. The setup page opens on the phone by itself. If it does not, scan the
   **right** QR code, or open **http://192.168.4.1/** in the phone's browser.
4. Tap your network in the list and type its password. For a hidden network,
   type its name in **Network name**. Tap **Connect**.
5. Watch the HUD: it shows **Connecting to** your network and then
   **Connected to** it. The phone leaves the setup hotspot by itself; you can
   close the page.

If the HUD shows **Could not join** (for example *wrong password*), tap
**Retry** and start again from step 2: each try uses a new hotspot password.
Tap **Cancel** at any time to stop; the HUD then rejoins the network it had
before. The setup hotspot closes by itself after 10 minutes.

### On the HUD

1. Tap **Scan**, then pick your network from the list. Or type the name in
   **Network (SSID)**.
2. Type the **Password**.
3. Tap **Save & Connect**.

### When it is connected

The tab shows **Connected to** your network and the signal strength in dBm.
The WiFi icon at the top of the main screen turns green.

To open the web interface, scan the QR code on the right of the WiFi tab with
your phone, or type **http://helixrf-hud.local/** in a browser on the same
network. If that name does not work on your computer, use the IP address shown
under the QR code.

To disconnect the HUD and erase its saved network, tap **Forget network** and
confirm with **Forget**. The HUD stays offline, also after a restart, until
you set up WiFi again.

## 4. Activate your licence

The HUD has a **Device ID**, made from the hardware. Your licence key is an
**activation code** (108 characters) made for that Device ID, so it works on
that display only.

Your unique licence key is emailed within 72 hours of successful payment.
Payment and invoicing are handled by our Merchant of Record, Paddle.com Market Ltd.
Nothing is shipped.

<figure markdown>
  ![Settings Licence tab with the Device ID, trial status, activation code field and Activate button](assets/images/settings-licence.webp){ loading=lazy }
  <figcaption>Settings → Licence. The Device ID is blurred in this picture.</figcaption>
</figure>

1. Tap **SETTINGS**, then the **Licence** tab.
2. Note the **Device ID** (for example `K7Q2-M9XD`) and send it to HelixRF:
   type it in the Device ID field at checkout when you order, or email it with
   your order number to [s21rc@helixrf.com](mailto:s21rc@helixrf.com).
3. When the activation code arrives, type it in the **activation code** field.
   Dashes, spaces and upper or lower case do not matter.
4. Tap **Activate**. The status changes to show the licence is active.

You can also activate in the web interface: open the **Licence** page, paste the
code in **Activation code** and click **Activate**. Pasting is easier than typing
108 characters on the screen.

<figure markdown>
  ![Web interface Licence page with Device ID, status and activation code field](assets/images/web-licence.webp){ loading=lazy }
  <figcaption>Licence page in the web interface.</figcaption>
</figure>

If the code is not accepted, the HUD shows one of these messages:

| Message | What to do |
|---|---|
| Enter the activation code first. | The field is empty. Type or paste the code. |
| That is not an activation code. It should be 108 letters and digits. | Part of the code is missing or extra characters were added. Copy it again from the email. |
| The code contains a typing error. Please check it character by character. | One character is wrong. Compare the code with the email. |
| This code does not match this device's ID. | The code was made for another Device ID. Check the Device ID you sent. |
| The code is valid but could not be saved. Please try again. | Tap **Activate** again. If it keeps failing, contact support. |

!!! tip "No key after 72 hours?"
    Check your spam folder first, then
    [contact us](https://helixrf.com/contact/) with your order number.

### 14-day trial

You can try all features for 14 days before you buy, with no registration.
On the **Licence** tab (on the screen or in the web interface), tap
**Start 14-day trial**. The status then shows the days left.

The trial can be started once. Without a licence or a running trial, decoding
and the web live display each run for 2 minutes after every power-on; the
network radio server is off.

## 5. Update the firmware

<figure markdown>
  ![Web interface Firmware page with file chooser and Upload and install button](assets/images/web-firmware.webp){ loading=lazy }
  <figcaption>Firmware page in the web interface.</figcaption>
</figure>

1. Download the newest file for your display and chip revision from
   [GitHub Releases](https://github.com/Helixrf/radio_hud/releases/latest). Its
   name ends in the same `<display>-<chip>` as the file you installed
   ([which file?](#which-file)). **Settings → Info** on the HUD shows the display
   model (from 0.8.5).
2. Open the web interface and click **Firmware**
   (**http://helixrf-hud.local/update**). **Running** shows the version now
   installed.
3. Click **Choose File** and pick the `.bin` file you downloaded.
4. Click **Upload & install**. The bar shows the progress, and the HUD restarts
   when the upload is done.

Settings and your licence are kept. The new firmware must run for 90 seconds
without problems before the HUD keeps it. If it fails, the HUD goes back to the
previous version by itself.

A file for another display or chip revision is refused, and the message tells
you what is wrong. Versions before 0.8.5 do not check the display model, so
choose the file with care when you update from one of those.

If you set a [web interface PIN](using/index.md#station), the browser asks for
it first.

!!! warning
    Keep the HUD powered during the upload.

## 6. Connect your radio

Continue with [Setup](setup/index.md).
