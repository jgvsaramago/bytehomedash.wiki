From a blank board to a working screen. More detail on every step is in [`device/README.md`](https://github.com/jgvsaramago/bytehomedash/blob/main/device/README.md).

## 1. Install the OS

> [!IMPORTANT]
> **No desktop needed.** The app draws straight to the display through Linux DRM/KMS with [flutter-pi](https://github.com/ardera/flutter-pi): no X11, no Wayland, no window manager, and not a web page in a kiosk browser. Install a **Lite / Minimal OS without a graphical interface**: the board's CPU, GPU and memory go to the dashboard instead of a desktop, it boots faster and there's less to break.

**Raspberry Pi 5:** flash *Raspberry Pi OS Lite (64-bit, Trixie)* with Raspberry Pi Imager. Set the hostname, user and SSH key there.

**Rock 5B:** use *Armbian Debian Trixie Minimal* with the **current** (mainline) kernel, not the *vendor* (Rockchip) kernel: its closed GPU driver doesn't work well with flutter-pi. The RK3588 boots only from SPI flash, eMMC or microSD, so:
1. Flash the image to a microSD card and boot from it, with the NVMe fitted.
2. Run `sudo armbian-install`, choose *Boot from SPI – system on SATA, USB or NVMe*, pick the NVMe, then **Boot from SPI/MTD flash**. It sits at about 95% for several minutes; don't interrupt it.
3. Power off, remove the card and boot.

Then, on either board, name the screen and allow passwordless sudo (the app's Restart / Shut down buttons need it):

```sh
sudo hostnamectl hostname dashboard-living-room      # one name per screen
echo "$USER ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/$USER
```

## 2. Run the setup

```sh
git clone https://github.com/jgvsaramago/bytehomedash.git ~/src/bytehomedash
cd ~/src/bytehomedash/device && sudo sh setup.sh
```

`setup.sh` detects the board and is safe to re-run. It installs:
- **System:** the packages, the patched flutter-pi and the `bytehomedash` service.
- **Display:** the boot splash and DDC/CI monitor control.
- **Sound and voice:** audio through PipeWire and the voice assistant (if a reSpeaker is plugged in).
- **Intercom:** the Hikvision SDK, only for a screen with an intercom ([[Intercom]]).
- **The app:** the latest release.
- **Settings:** a template for `/etc/bytehomedash.env`, if you don't have one yet.

**Options:** environment variables for the setup, such as the intercom network, a specific app version or building the app yourself. See [[Configuration]].

## 3. Fill in the settings

Edit `/etc/bytehomedash.env` (root, mode 600). Every key is in the template, commented out. Uncomment the ones you use and fill them in. At least:

```sh
HA_URL=http://homeassistant.local:8123
HA_TOKEN=...          # Home Assistant: your profile → Security → Long-lived access tokens
```

Add MQTT if you use it ([[Configuration]]). The intercom is optional: leave its lines out for a screen without one ([[Intercom]]). Without `HA_URL` and `HA_TOKEN`, the screen asks for the URL and token on first start.

## 4. Install the integration in Home Assistant

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=jgvsaramago&repository=bytehomedash&category=integration)

1. Click the button above to open ByteHomeDash in HACS, and install it. Or, by hand: in HACS, add `https://github.com/jgvsaramago/bytehomedash` as a **custom repository** (type *Integration*) and install **ByteHomeDash**.
2. Restart Home Assistant.
3. Add the integration: click the button below, or go to *Settings → Devices & services → Add integration → ByteHomeDash*.

   [![Open your Home Assistant instance and start setting up ByteHomeDash.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=bytehomedash)
4. Open **ByteHomeDash** in the sidebar and check the entities it chose ([[Home Assistant integration]]).

Use the integration and the app from the **same release**.

## 5. Reboot

```sh
sudo reboot
```

The splash shows, then the app. Logs: `journalctl -u bytehomedash -f`.

## Optional

- **Intercom:** a Hikvision door station, its network and settings, added now or later ([[Intercom]]).
- **Voice assistant:** add the screen to Home Assistant's ESPHome integration ([[Voice assistant]]).
- **More screens:** repeat with another hostname. All screens share the integration's settings.
