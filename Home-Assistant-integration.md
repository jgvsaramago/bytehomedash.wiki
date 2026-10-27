The **ByteHomeDash** integration (`custom_components/bytehomedash`) is the screens' home in Home Assistant. It does three things:

- **The settings panel** (*ByteHomeDash* in the sidebar, admins only): every entity the screens show is chosen here.
- **A shared store:** what the screens edit themselves (meal plan, tasks, messages, doorbell history) lives in Home Assistant's storage, so every screen shows the same. It is never kept on one screen only.
- **Tools for the conversation agent:** see [[Voice assistant]].

## Install

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=jgvsaramago&repository=bytehomedash&category=integration)

1. Click the button above to open ByteHomeDash in HACS, and download it. Or, by hand: in HACS, add `https://github.com/jgvsaramago/bytehomedash` as a **custom repository** (type *Integration*) and download **ByteHomeDash**.
2. Restart Home Assistant.
3. Add the integration: click the button below, or go to *Settings → Devices & services → Add integration → ByteHomeDash*. There is nothing to fill in.

   [![Open your Home Assistant instance and start setting up ByteHomeDash.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=bytehomedash)

HACS offers updates when a new [release](https://github.com/jgvsaramago/bytehomedash/releases) comes out. Update the app on the screens to the same release ([[Updating]]).

## The panel

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/panel_overview.png" width="80%" alt="The ByteHomeDash panel: its sections and the connected screen"></p>

On first start the integration fills every setting with a best guess from your Home Assistant. Guessed values are marked **Automatic**. Changing one fixes your choice, after a confirmation; you can also hand it back to the automatic choice.

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/panel_automatic.png" width="60%" alt="Turning automatic fill back on asks first"></p>

| Section | What you set |
|---|---|
| **Family / People** | The household members: name, colour, personal calendar, personal to-do list, voice id (for speaker identification) and their Home Assistant person (for sending pages to their phone). |
| **Other calendars** | Other calendars to show, such as holidays and shared calendars. |
| **Lists** | The to-do lists in Lists, such as Shopping. |
| **Rooms** | The rooms (from Home Assistant's areas) and what each shows. |
| **House** | Scenes, locks and gates, cameras, alarm and water heater. |
| **Energy** | The energy flow (solar, battery, grid) and the individual consumers. |
| **Weather** | The weather entity and an optional weather station. |
| **Cars** | Electric or fuel cars and their entities. |
| **Vacuums** | Robot vacuums and their entities. |
| **Voice assistant** | The assistant's name and settings. |

The panel also shows which screens are connected right now.


Some of the sections:

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/panel_people.png" width="32%" alt="Family: the household members"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/panel_rooms.png" width="32%" alt="Rooms"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/panel_lists.png" width="32%" alt="Lists"></p>
<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/panel_house.png" width="32%" alt="House: scenes, locks and cameras"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/panel_energy.png" width="32%" alt="Energy"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/panel_cars.png" width="32%" alt="Cars"></p>
<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/panel_vacuums.png" width="32%" alt="Robot vacuums"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/panel_mobile.png" width="32%" alt="The panel on a phone"></p>
<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/panel_voice.png" width="60%" alt="Voice assistant: the satellite, the assistant and each person's phone"></p>

## Sending pages to a phone

The Assistant can send a web page to a household member's phone, as a notification that opens it. Set up the phone like this:

- **Phone:** it needs the Home Assistant Companion app.
- **Person:** in *People*, set the member's **Person in Home Assistant**. If you leave it empty, the Home Assistant person with the same name is used.
- **Notification service:** that person's device trackers from the Companion app give the `notify.mobile_app_*` service to use.

## What the screens need from Home Assistant

- **Connection:** a long-lived access token (in the screen's `/etc/bytehomedash.env` or entered on the screen).
- **MQTT, optional:** for each screen's own device in Home Assistant (brightness, on/off, theme, volume, restart/shut down, vitals).
- **Voice, optional:** an Assist pipeline, and an LLM conversation agent for the agent tools.
