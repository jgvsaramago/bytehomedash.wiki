The **ByteHomeDash** integration (`custom_components/bytehomedash`) is the screens' home in Home Assistant. It does three things:

- **The settings panel** (*ByteHomeDash* in the sidebar, admins only): every entity the screens show is chosen here.
- **A shared store:** what the screens edit themselves (meal plan, tasks, recados, doorbell history) lives in Home Assistant's storage, so every screen shows the same. It is never kept on one screen only.
- **Tools for the conversation agent:** see [[Voice assistant]].

## Install

1. In HACS, add `https://github.com/jgvsaramago/bytehomedash` as a **custom repository** (type *Integration*) and download **ByteHomeDash**.
2. Restart Home Assistant.
3. Go to *Settings → Devices & services → Add integration → ByteHomeDash*. There is nothing to fill in.

HACS offers updates when a new [release](https://github.com/jgvsaramago/bytehomedash/releases) comes out. Update the app on the screens to the same release ([[Updating]]).

## The panel

On first start the integration fills every setting with a best guess from your Home Assistant. Guessed values are marked **Automático**. Changing one fixes your choice, after a confirmation; you can also hand it back to the automatic choice.

| Section | What you set |
|---|---|
| **Família / Pessoas** | The household members: name, colour, personal calendar, personal to-do list, voice id (for speaker identification) and their Home Assistant person (for sending pages to their phone). |
| **Calendários** | Other calendars to show, such as holidays and shared calendars. |
| **Listas** | The to-do lists in Listas, such as Compras. |
| **Divisões** | The rooms (from Home Assistant's areas) and what each shows. |
| **Casa** | Scenes, locks and gates, cameras, alarm and water heater. |
| **Energia** | The energy flow (solar, battery, grid) and the individual consumers. |
| **Meteorologia** | The weather entity and an optional weather station. |
| **Carros** | Electric or fuel cars and their entities. |
| **Aspiradores** | Robot vacuums and their entities. |
| **Assistente de voz** | The assistant's name and settings. |

The panel also shows which screens are connected right now.

## Sending pages to a phone

The Assistente can send a web page to a household member's phone, as a notification that opens it. Set up the phone like this:

- **Phone:** it needs the Home Assistant Companion app.
- **Person:** in *Pessoas*, set the member's **Pessoa no Home Assistant**. If you leave it empty, the Home Assistant person with the same name is used.
- **Notification service:** that person's device trackers from the Companion app give the `notify.mobile_app_*` service to use.

## What the screens need from Home Assistant

- **Connection:** a long-lived access token (in the screen's `/etc/bytehomedash.env` or entered on the screen).
- **MQTT, optional:** for each screen's own device in Home Assistant (brightness, on/off, theme, volume, restart/shut down, vitals).
- **Voice, optional:** an Assist pipeline, and an LLM conversation agent for the agent tools.
