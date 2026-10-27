## First, the logs

Connect to the screen from your computer ([[Installation]], step 3). The logs show what the app is doing and why something fails:

```sh
journalctl -u bytehomedash -f              # the app
journalctl -u linux-voice-assistant -f     # the voice assistant
systemctl status bytehomedash
```

## The screen stays black or the app keeps restarting

- **Service and errors:** `systemctl status bytehomedash`, then the log above.
- **Rock 5B:** use the *current* (mainline) Armbian kernel, not the *vendor* (Rockchip) one. The log line "Could not create drmdev from …" is harmless: flutter-pi tries both DRM devices.
- **Rotation:** if the display is rotated wrongly, set `ROTATION` and re-run `setup.sh`.

## It doesn't connect to Home Assistant

- **The screen shows no calendar, house or other data:** the settings file is probably missing `HA_URL` or `HA_TOKEN`, or they still start with `#` ([[Installation]], step 5).
- **Settings:** check `HA_URL` and `HA_TOKEN` in `/etc/bytehomedash.env`, then `sudo systemctl restart bytehomedash`.
- **Local names:** `homeassistant.local` needs mDNS; `setup.sh` installs it. Try the IP address instead.
- **Integration:** make sure it's installed, added under *Devices & services* and on the same release as the app.

## Features are missing or show errors

The app and the integration are probably on different releases. Update both ([[Updating]]).

## The doorbell doesn't ring on the screen

A red banner at the top of the screen says why: SDK missing, wrong password, indoor station unreachable…

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/doorbell_banner.png" width="32%" alt="The red banner when the doorbell can't reach the screen"></p>

- **Network:** the board needs its port on the intercom network ([[Intercom]]). Check with `ping` to the indoor station.
- **Settings:** check `SIP_SERVER`, `SIP_NUMBER` and `SIP_PASSWORD`.
- **Lockout:** a wrong password locks Hikvision logins for a while. The app only retries every 10 minutes, so it doesn't extend the lockout.

## Monitor brightness or standby doesn't work

- **Detection:** `ddcutil detect` should list the monitor. The monitor must support DDC/CI and have it enabled in its menu.
- **Rock 5B:** the monitor must be on **HDMI0**. After changing monitors, capture its EDID again (see `device/README.md`, section 3).

## The voice assistant doesn't react

- **reSpeaker:** it must be plugged in when `setup.sh` runs; the voice assistant is only switched on with it. Re-run `setup.sh` after plugging it in (or after swapping it).
- **No sound from the reSpeaker's speaker:** re-run `setup.sh` with it plugged in; it makes it the default output and turns up its hardware volume.
- **Home Assistant:** the satellite must be added to the ESPHome integration (port 6053) and have an Assist pipeline.
- **Tools:** for the agent tools, select **ByteHomeDash** in the conversation agent's *Control Home Assistant* options ([Voice assistant › Turn on the agent tools](Voice-assistant#turn-on-the-agent-tools)).

## The board resets by itself (Rock 5B)

Usually power. Use a 5 V / 5 A supply. After an unexplained reset, read the end of `/var/lib/blackbox/previous-boot.log`. It has input voltage, temperatures, clocks and load once a second, up to the moment the board went down.
