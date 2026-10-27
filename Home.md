[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/H6L329JLEM)

**ByteHomeDash** turns a small Linux board and a portrait touch monitor into a wall-mounted home screen for [Home Assistant](https://www.home-assistant.io/). It runs a Flutter app full screen with [flutter-pi](https://github.com/ardera/flutter-pi), with no desktop underneath. A companion Home Assistant integration lets you configure it from Home Assistant.

## What it does

- **The household at a glance:** the house, this week's calendar, today's tasks, meals and shopping list.
- **Pages:** Calendário, Tarefas, Refeições, Listas, Casa and Música. Casa covers rooms, climate, energy, cars, vacuums and cameras.
- **Intercom:** answer a Hikvision door station from the screen, with live video, two-way audio and door opening. Every ring is kept in a call history with a picture.
- **Voice assistant on screen (Nabu):** the answer appears as it's spoken, and web results show as cards. You can send pages to a phone, follow recipes in Modo cozinha and leave messages (Recados) for the family. It also recognises who is speaking.
- **A browser:** floating, modal or full screen, with its own volume.
- **The screen in Home Assistant:** brightness, on/off, theme, volume and the board's sensors, over MQTT.

The interface is in European Portuguese.

## How it fits together

| Part | Where | What it does |
|---|---|---|
| **App** | the board | The Flutter app the screen shows. It connects to Home Assistant over its WebSocket API. |
| **Integration** | Home Assistant | The settings panel in the sidebar and the store the screens share. It also adds tools for the conversation agent. |
| **Board setup** | the board | `device/setup.sh`: OS packages, flutter-pi, services, audio, voice assistant and intercom pieces. |

The app never looks for entities by itself. Every entity it shows is chosen in the integration's panel, which fills in best guesses on first start.

## Start here

1. [[Hardware]]: what you need.
2. [[Installation]]: from a blank board to a working screen.
3. [[Home Assistant integration]]: the panel and its settings.
4. Optional: [[Voice assistant]] and [[Intercom]].

Then see [[Using the screen]], the [[Configuration]] reference, [[Updating]], [[Troubleshooting]] and [[Development]].
