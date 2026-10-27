The screen can answer a **Hikvision** video intercom on its own, without Home Assistant or Asterisk in the call path.

Tested with a DS-KV8413 door station and a DS-KH8350 indoor station. Other Hikvision models that speak the same protocols may work.

## Optional

The intercom is optional, per screen. A screen without one works fully; it simply has no door:

- **Home:** the first of the House cameras takes the door's place.
- **House:** the Security section shows only the cameras, the first one wider.
- **Settings:** the Intercom section says it's off and where to set it up.
- **Voice assistant:** "who rang?" answers that no screen has an intercom, and "show the door" does nothing.
- **Setup:** `setup.sh` doesn't install the Hikvision SDK and leaves the network alone.

**To add it later:** set up the network and the settings below, re-run `setup.sh` (it installs the SDK once `INDOOR_HOST` is set) and restart the app. **To remove it:** delete or comment out the `DOOR_*`, `INDOOR_*` and `SIP_*` lines and restart the app.

What decides it is `DOOR_HOST` in `/etc/bytehomedash.env`: with it, the screen has an intercom; without it, it doesn't.

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/no_intercom_home.png" width="32%" alt="Home without an intercom: a camera in its place"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/no_intercom_settings.png" width="32%" alt="Settings: the intercom is off"></p>

## What it does

- **Ringing:** the screen registers with the indoor station as an **indoor extension** over SIP. A ring arrives as a SIP call, wakes the screen and shows the door.
- **Talking:** two-way audio through the reSpeaker (or listening only without a microphone).
- **Opening the door:** from the screen, during or outside a call.
- **Live video:** from the door station's RTSP stream, hardware-decoded on the Rock 5B.
- **Call history:** every ring with a picture of who rang, whether it was answered (on the screen or the indoor station) and whether the door was opened.
- **Who answered on the indoor station:** read through Hikvision's HCNetSDK.

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/intercom.png" width="32%" alt="A doorbell ring"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/intercom_history.png" width="32%" alt="The door call history"></p>
<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/intercom_call.png" width="32%" alt="During a call"></p>

## The intercom network

The intercom devices usually sit on their own network. The board needs a port on it with a **static address and no gateway**, next to its normal home connection.

`setup.sh` can configure it:

```sh
# Rock 5B: match the ports by MAC address
sudo INTERCOM_ADDR=192.168.100.201/24 HOME_MAC=aa:bb:… INTERCOM_MAC=cc:dd:… sh setup.sh
# Pi 5: an existing NetworkManager connection
sudo INTERCOM_ADDR=192.168.100.201/24 INTERCOM_CON="Wired connection 1" sh setup.sh
```

## Settings

In `/etc/bytehomedash.env`:

```sh
DOOR_HOST=192.168.100.1        # door station
DOOR_USER=admin
DOOR_PASSWORD=...
INDOOR_HOST=192.168.100.2      # indoor station
INDOOR_USER=admin
INDOOR_PASSWORD=...
SIP_SERVER=192.168.100.2       # the indoor station
SIP_NUMBER=...                 # the extension number it provisioned
SIP_PASSWORD=...               # the indoor station's admin password
```

Then `sudo systemctl restart bytehomedash`. A red banner on the screen tells you when the doorbell can't work, and why (SDK missing, wrong password, unreachable…).

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/intercom_tones.png" width="32%" alt="Settings › Intercom: the ringtone and its volume"></p>

## Hikvision HCNetSDK

The SDK is Hikvision's proprietary library, so it isn't in the repository. Hikvision publishes it only for x86 Linux and Windows, not for 64-bit ARM.

`setup.sh` downloads the aarch64 build from [pergolafabio/Hikvision-Addons](https://github.com/pergolafabio/Hikvision-Addons), pinned to one commit and checked file by file against `device/hcnetsdk/SHA256SUMS`. It installs it to `/opt/hcnetsdk`, but only for a screen with an intercom (`INDOOR_HOST` set, or `INTERCOM_ADDR` given). `HIK_SDK=1` installs it anyway, `HIK_SDK=0` never.

Without the SDK, rings still arrive over SIP. The screen just can't tell when someone answered on the indoor station.
