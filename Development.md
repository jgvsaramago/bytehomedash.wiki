## Layout

| Path | What's in it |
|---|---|
| `lib/` | The Flutter app. `lib/src/kiosk/` is the interface: pages, modals and widgets. `lib/src/services/` has the board and intercom services, and `lib/src/ha_client/` the Home Assistant WebSocket client. |
| `custom_components/bytehomedash/` | The Home Assistant integration: storage and websocket commands, the sidebar panel (`frontend/`), and the agent tools (`llm_api.py`, `household_tools.py`). |
| `device/` | Board setup: `setup.sh`, the systemd services, the boot splash, the Rock 5B overlay, the Hikvision SDK checksums and `install-app.sh`. |
| `tool/` | `deploy.sh` (build on a board and run it) and `release.sh`. |
| `.github/workflows/release.yml` | Builds and publishes a release. |

## Patched upstreams

Changes to other projects live in forks, each with a `BYTEHOMEDASH.md` that explains them:

- [jgvsaramago/flutter-pi](https://github.com/jgvsaramago/flutter-pi): live video, the WPE web view plugin and fixes.
- [jgvsaramago/linux-voice-assistant](https://github.com/jgvsaramago/linux-voice-assistant): the ESPHome name, runs stuck in "listening", and speaker identification.

## Running it on a computer

```sh
flutter run -d macos     # or linux, chrome…
```

Give it your Home Assistant with the `HA_URL` and `HA_TOKEN` environment variables, or `--ha-url=…` and `--ha-token=…` (`?ha-url=…&ha-token=…` on the web build). For demo data instead of a real Home Assistant, run with `--demo` (or `DEMO=true`; `?demo=true` on the web build).

## Building and running on a board

Set the board up with the Flutter SDK, then deploy from the repo root:

```sh
sudo FLUTTER_SDK=1 sh setup.sh              # on the board, once
tool/deploy.sh pi@dashboard-living-room.local      # from your computer
```

`deploy.sh` syncs the source to the board and builds there. It uses the `pi5` engine on a Pi 5 and `generic` elsewhere. Then it stops the service, replaces `~/bytehomedash/app` and starts it again.

Format with `dart format -l 160`.

**Pi release compiler gotcha:** null-aware collection elements (`?x` in a list or map literal) crash the release compiler on the board. Use `if (x case final v?) v`.

## Making a release

1. Set the same version in `pubspec.yaml` and `custom_components/bytehomedash/manifest.json`.
2. Describe it under `## X.Y.Z` in `CHANGELOG.md`, with **App** and **Home Assistant integration** sections.
3. Commit and push, then run `tool/release.sh`.

The script tags `vX.Y.Z`. GitHub Actions then builds the app on an arm64 runner and publishes the release with the bundles, their checksums and the changelog section as notes.

## How some pieces work

**Web results as cards.** The conversation agent finds pages with its own web search. The integration's `show_web_results(urls)` tool (`llm_api.py`) reads each page's own data, schema.org JSON-LD or else its Open Graph preview (`web_cards.py`), and sends the cards to the screen whose voice satellite asked (matched by name), or for a typed request to the screen with the Assistant open. Nothing on a card is written by the agent. `open_result(n)` opens one.

**Sending to a phone.** `phones.py` finds a member's phone from their Home Assistant person (panel → People → *Person in Home Assistant*, or the person with the same name): its Companion app device trackers give the `notify.mobile_app_*` service.

**Speaker identification.**
- Recognition runs in the Linux Voice Assistant fork (`linux_voice_assistant/speaker_id`, see its `docs/speaker_identification.md`): TitaNet-small on the CPU, at the end of speech while Home Assistant transcribes.
- Each run is reported as the event `esphome.lva_speaker` (pending, then the result) with the satellite's device id.
- The integration (`speakers.py`) keeps the latest result per satellite, waits up to 2 s for a pending one when the agent starts its turn, and adds who is speaking (and their calendar and to-do list) to that turn's instructions. It also tells the satellite's screen.
- Enrolling from the screen (`lib/src/services/voice_enrolment.dart`) runs the voice assistant's own CLI, `python -m linux_voice_assistant.speaker_id --json`, which also works by hand over SSH.

**Credentials storage.** The Home Assistant URL and token are kept with `shared_preferences`, not `flutter_secure_storage`: its Linux backend needs a D-Bus secret service (gnome-keyring, kwallet…) that a kiosk doesn't run, and it has no web implementation. The screen is a single-user, physically secured panel; secrets the board needs are in `/etc/bytehomedash.env` (root, mode 600).

## Contributing

Issues and pull requests are welcome. Keep personal data out of the repository: names, addresses, tokens and real entity ids. Machine-specific values go in `/etc/bytehomedash.env`.
