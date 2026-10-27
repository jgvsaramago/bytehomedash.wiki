## `/etc/bytehomedash.env`

The screen's settings and secrets. It is owned by root, mode 600, and never goes in git. `setup.sh` installs a commented template (`device/bytehomedash.env.example`) when the file is missing.

Uncomment the lines you use: an empty value counts as set. Then run `sudo systemctl restart bytehomedash`.

| Key | What it is |
|---|---|
| `HA_URL` | Home Assistant's address, e.g. `http://homeassistant.local:8123`. |
| `HA_TOKEN` | A long-lived access token (your profile → Security). **Required**, with `HA_URL`: without them the screen shows no data. |
| `MQTT_HOST`, `MQTT_PORT`, `MQTT_USERNAME`, `MQTT_PASSWORD` | The MQTT broker, for the screen's device in Home Assistant. |
| `DOOR_HOST`, `DOOR_USER`, `DOOR_PASSWORD` | The Hikvision door station (video, opening the door). **The intercom is optional:** without `DOOR_HOST` the screen has none ([[Intercom]]). Optional: `DOOR_PORT`, `DOOR_CHANNEL`, `DOOR_NO`. |
| `INDOOR_HOST`, `INDOOR_USER`, `INDOOR_PASSWORD` | The Hikvision indoor station (call state). Optional: `INDOOR_PORT` (default 8000). |
| `SIP_SERVER`, `SIP_NUMBER`, `SIP_PASSWORD` | The SIP extension: the indoor station, the extension number it provisioned and its admin password. Optional: `SIP_SERVER_PORT` (default 5065), `SIP_LOCAL_PORT` (default 5060). |
| `SCREEN_NAME` | How the screen appears in Home Assistant (default: the hostname). |
| `HIK_SDK_DIR` | Where the Hikvision SDK is (default `/opt/hcnetsdk`). |

## `setup.sh` options

Set them as environment variables: `sudo NAME=value sh setup.sh`.

| Variable | Default | What it does |
|---|---|---|
| `ROTATION` | `270` | flutter-pi's rotation. The default suits a portrait panel that scans out landscape. |
| `APP_VERSION` | latest | The release to install, e.g. `v0.12.0`. `none` leaves the app as it is. |
| `FLUTTER_SDK=1` | off | Installs the Flutter SDK on the board, to build the app there ([[Development]]). |
| `FLUTTER_VERSION` | `3.44.6` | The Flutter SDK version, with `FLUTTER_SDK=1`. |
| `REBUILD_FLUTTER_PI=1` | off | Rebuilds flutter-pi even if it's already installed. |
| `FLUTTER_PI_REPO`, `LVA_REPO` | the ByteHomeDash forks | Other flutter-pi or Linux Voice Assistant forks to build from. |
| `HIK_SDK` | only with an intercom | `1` installs the Hikvision SDK, `0` skips it. By default it's installed when `INDOOR_HOST` is set or `INTERCOM_ADDR` is given. |
| `INTERCOM_ADDR` | — | Configures the intercom network with this static address, e.g. `192.168.100.201/24`. |
| `HOME_MAC`, `INTERCOM_MAC` | — | Rock 5B: the home and intercom ports' MAC addresses (with `INTERCOM_ADDR`). |
| `INTERCOM_CON` | `Wired connection 1` | Pi 5: the NetworkManager connection on the intercom network. |

## Several screens

Give each screen its own hostname (or `SCREEN_NAME`). All screens share the integration's settings and the household data. Each one gets its own device in Home Assistant, and its own voice satellite if it has a reSpeaker.
