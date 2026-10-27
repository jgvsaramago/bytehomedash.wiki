> [!IMPORTANT]
> **No desktop needed.** The app draws straight to the display through Linux DRM/KMS with [flutter-pi](https://github.com/ardera/flutter-pi): no X11, no Wayland, no window manager, and not a web page in a kiosk browser. Install a **Lite / Minimal OS without a graphical interface**: the board's CPU, GPU and memory go to the dashboard instead of a desktop, it boots faster and there's less to break.

## Boards

Two boards are supported and tested.

| | Raspberry Pi 5 | Radxa Rock 5B (RK3588) |
|---|---|---|
| OS | Raspberry Pi OS Trixie Lite (64-bit) | Armbian Trixie **Minimal**, **"current"** kernel |
| GPU driver | `vc4`/`v3d` + Mesa | `panthor` + Mesa |
| Boot media | microSD or NVMe | NVMe, bootloader in SPI flash |
| App build | `pi5` | `generic` |
| Monitor brightness/standby (DDC/CI) | works out of the box | uses an overlay that `setup.sh` installs |
| Door video decoding | software | hardware (`rkvdec`), software as fallback |

Any other 64-bit ARM board with a mainline Mesa GPU driver may work with the `generic` build, but it isn't tested.

**Rock 5B notes**
- Use the Armbian image with the *current* (mainline) kernel, not the *vendor* (Rockchip) one. The vendor image's closed GPU driver doesn't work well with flutter-pi.
- Power it from a 5 V / 5 A USB-C supply, such as the Raspberry Pi 5 one. Its bootloader doesn't negotiate USB-PD, and 5 V at 3 A browns out under load.
- Fit a heatsink.

## Monitor

- A touch monitor, mounted portrait. The app is laid out for 1440 × 2560 and scales to the panel.
- HDMI (on the Rock 5B, **HDMI0**).
- **DDC/CI** support, so the app can set brightness and put the monitor in standby.

Tested monitors:

| Monitor | Connection | Brightness control | On/off control |
|---|---|---|---|
| [UPERFECT UMAX 22](https://uperfect.com/products/22-inch-monitor?variant=40452206002248) | HDMI + USB (touch) | Yes (DDC/CI) | Yes (DDC/CI) |

## Voice (optional)

- A **Seeed reSpeaker XVF3800** (USB): microphone array with echo cancellation, plus a speaker output. Without it the screen works fully by touch, and the Assistant can still be typed to.

## Intercom (optional)

- A **Hikvision** door station and indoor station. Tested with a DS-KV8413 door station and a DS-KH8350 indoor station. See [[Intercom]].
- A second Ethernet port on the board for the intercom network, such as an M.2 or USB adapter on the Rock 5B. On the Pi 5, Wi-Fi can be the home network with Ethernet on the intercom network.

## Home Assistant

- A recent Home Assistant (2024.8 or later), with [HACS](https://hacs.xyz/) to install the integration.
- An MQTT broker (such as the Mosquitto add-on) if you want the screen's controls and sensors in Home Assistant.
- For the voice assistant: an Assist pipeline with a conversation agent. An LLM agent is needed for the agent tools (cards, Cooking mode, Messages…).
