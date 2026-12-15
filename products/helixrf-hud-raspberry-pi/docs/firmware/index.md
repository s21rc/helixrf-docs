# Updates

New versions of the HUD come as one update file for all supported Raspberry Pi
models:

`helixrf-hud-v<version>-RaspberryPi.hudpkg`

Download it from
[GitHub → Helixrf/radio_hud_pi → Releases](https://github.com/Helixrf/radio_hud_pi/releases/latest), under **Assets**.
What changed in each version is in the [release notes](../release-notes/index.md).

[Download the latest update](https://github.com/Helixrf/radio_hud_pi/releases/latest){ .md-button .md-button--primary }

## Check your version

The version now installed is shown:

- on the screen: **Settings → Info**, and **Settings → Status**
- in the web interface: **Firmware** page (**Running**) and the **Home** page

## Install an update

<figure markdown>
  ![Web interface Firmware page with Software update, the running version, the file chooser and the Upload and install button](../assets/images/web-firmware.webp){ loading=lazy }
  <figcaption>Firmware page in the web interface.</figcaption>
</figure>

1. Download the newest `.hudpkg` file on your PC. You do not need to unpack it.
2. Open the web interface and click **Firmware**
   (**http://helixrf-hud.local/update**). **Running** shows the version now
   installed.
3. Click **Choose File** and pick the `.hudpkg` file.
4. Click **Upload & install**. The bar shows the upload; then the page says
   **Installed - the device is restarting**.
5. The HUD restarts within a few seconds. About a minute later, a notice on the
   screen shows the result.

<figure markdown>
  ![Main screen with a green-framed notice: Version installed, Click to close](../assets/images/update-notice.webp){ loading=lazy }
  <figcaption>The notice after a successful update. Click it to close it; it closes by itself after 30 seconds.</figcaption>
</figure>

Settings and your licence are kept.

If you set a [web interface PIN](../using/index.md#station), the browser asks for
it first.

!!! warning
    Keep the Raspberry Pi powered during the update and for a minute after the
    restart.

## If an update fails

Every update file is signed by HelixRF. A file that is not a HelixRF update for
the Raspberry Pi, or that was changed or damaged on the way, is refused, and the
HUD keeps running the version it has.

The new version must run 60 seconds without problems before the HUD keeps it.
If it fails, the HUD goes back to the version it had before by itself. The
notice on the screen then has an amber frame and says so, and the **Firmware**
page shows the result under **Last update**.

If the HUD does not start at all, write the SD card again with the newest image
([Getting started](../getting-started.md#2-write-the-sd-card)) and enter your
activation code again.

[Release notes →](../release-notes/index.md){ .md-button }
