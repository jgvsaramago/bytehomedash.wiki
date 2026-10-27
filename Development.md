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

It asks for a Home Assistant URL and token on first start. For demo data instead of a real Home Assistant, run with `--demo` (or `DEMO=true`; `?demo=true` on the web build).

## Building and running on a board

Set the board up with the Flutter SDK, then deploy from the repo root:

```sh
sudo FLUTTER_SDK=1 sh setup.sh              # on the board, once
tool/deploy.sh pi@dashboard-sala.local      # from your computer
```

`deploy.sh` syncs the source to the board and builds there. It uses the `pi5` engine on a Pi 5 and `generic` elsewhere. Then it stops the service, replaces `~/bytehomedash/app` and starts it again.

Format with `dart format -l 160`.

**Pi release compiler gotcha:** null-aware collection elements (`?x` in a list or map literal) crash the release compiler on the board. Use `if (x case final v?) v`.

## Making a release

1. Set the same version in `pubspec.yaml` and `custom_components/bytehomedash/manifest.json`.
2. Describe it under `## X.Y.Z` in `CHANGELOG.md`, with **App** and **Home Assistant integration** sections.
3. Commit and push, then run `tool/release.sh`.

The script tags `vX.Y.Z`. GitHub Actions then builds the app on an arm64 runner and publishes the release with the bundles, their checksums and the changelog section as notes.

## Contributing

Issues and pull requests are welcome. Keep personal data out of the repository: names, addresses, tokens and real entity ids. Machine-specific values go in `/etc/bytehomedash.env`.
