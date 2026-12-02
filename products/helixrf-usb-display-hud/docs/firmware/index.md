# Firmware

The latest firmware is always available from
[GitHub → Helixrf/radio_hud → Releases](https://github.com/Helixrf/radio_hud/releases/latest).
What changed in each version is in the [release notes](../release-notes/index.md).

[Download the latest firmware](https://github.com/Helixrf/radio_hud/releases/latest){ .md-button .md-button--primary }

## Files

Each release on GitHub has these files under **Assets**:

| File | What it is |
|---|---|
| `helixrf-hud-v<version>-JC8012P4A1C.bin` | The firmware. The same file is used for the first install over USB and for updates over WiFi. `JC8012P4A1C` is the display it is made for. |
| `SHA256SUMS.txt` | Checksums, to check the download (optional). |
| `README.txt` | Short install notes and what is new. |
| `LICENSE.txt`, `THIRD_PARTY_NOTICES.txt` | Licence terms (EULA) and open-source notices. |

??? note "Check the download (optional)"
    On Windows, in the download folder:

    ```
    certutil -hashfile helixrf-hud-v0.8.3-JC8012P4A1C.bin SHA256
    ```

    On macOS or Linux: `shasum -a 256 helixrf-hud-v0.8.3-JC8012P4A1C.bin`.
    The result must match the line for that file in `SHA256SUMS.txt`.

## Check your version

The version now installed is shown:

- on the display: **Settings → Info**, and **Settings → Status → Firmware**
- in the web interface: **Firmware** page (**Running**) and the **Home** page

## First install (USB)

Write the file at address **0x0** with the
[HelixRF web flasher](https://helixrf.com/tools/esp-flasher/) or Espressif's
esptool. Step by step: [Getting started → Install](../getting-started.md#2-install).

## Update (WiFi)

Once the HUD is on your WiFi, update it from the web interface: open the
**Firmware** page (**http://helixrf-hud.local/update**), choose the downloaded
`.bin` file and click **Upload & install**.
Step by step: [Getting started → Update the firmware](../getting-started.md#5-update-the-firmware).

Settings and your licence are kept. A file that is not HelixRF HUD firmware is
refused before anything is written.

## If an update fails

The new firmware must run for 90 seconds without problems before the HUD keeps
it. If it fails, the HUD goes back to the previous version by itself.

If the display does not start at all, install the firmware over USB again, as
for the [first install](../getting-started.md#2-install). Unplug the radio's USB
cable from the display first.

[Release notes →](../release-notes/index.md){ .md-button }
