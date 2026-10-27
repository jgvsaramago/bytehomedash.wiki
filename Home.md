[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/H6L329JLEM)

**ByteHomeDash** joins the family wall panel (shared calendar, meals, tasks, shopping list, messages) and the smart home dashboard in one screen. It turns a small Linux board and a portrait touch monitor into a wall-mounted home screen for [Home Assistant](https://www.home-assistant.io/). It runs a Flutter app full screen with [flutter-pi](https://github.com/ardera/flutter-pi), with no desktop underneath. A companion Home Assistant integration lets you configure it from Home Assistant.

## What it does

- **Straight to the screen, no desktop:** the app draws straight to the display through DRM/KMS, so a Lite/Minimal OS without a graphical interface is all it needs, and the board's resources go to the dashboard.
- **The household at a glance:** the house, this week's calendar, today's tasks, meals and shopping list.
- **Pages:** Calendar, Tasks, Meals, Lists, House and Music. House covers rooms, climate, energy, cars, vacuums and cameras.
- **Intercom (optional):** answer a Hikvision door station from the screen, with live video, two-way audio and door opening. Every ring is kept in a call history with a picture.
- **Voice assistant on screen (Nabu):** the answer appears as it's spoken, and web results show as cards. You can send pages to a phone, follow recipes in Cooking mode and leave messages for the family. It also recognises who is speaking.
- **A browser:** floating, modal or full screen, with its own volume.
- **The screen in Home Assistant:** brightness, on/off, theme, volume and the board's sensors, over MQTT.

The interface is in English and Portuguese, and follows Home Assistant's language. More languages are welcome: see [CONTRIBUTING.md](https://github.com/jgvsaramago/bytehomedash/blob/main/CONTRIBUTING.md).

## How it fits together

| Part | Where | What it does |
|---|---|---|
| **App** | the board | The Flutter app the screen shows. It connects to Home Assistant over its WebSocket API. |
| **Integration** | Home Assistant | The settings panel in the sidebar and the store the screens share. It also adds tools for the conversation agent. |
| **Board setup** | the board | `device/setup.sh`: OS packages, flutter-pi, services, audio, voice assistant and, for a screen with an intercom, its pieces. |

The app never looks for entities by itself. Every entity it shows is chosen in the integration's panel, which fills in best guesses on first start.

## Start here

1. [[Hardware]]: what you need.
2. [[Installation]]: from a blank board to a working screen.
3. [[Home Assistant integration]]: the panel and its settings.
4. Optional: [[Voice assistant]] and [[Intercom]].

Then see [[Using the screen]], the [[Configuration]] reference, [[Updating]], [[Troubleshooting]] and [[Development]].
