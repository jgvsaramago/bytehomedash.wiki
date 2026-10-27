## One version for everything

Each [release](https://github.com/jgvsaramago/bytehomedash/releases) has:

- **The app**, already built for flutter-pi:
  - `bytehomedash-vX.Y.Z-generic.tar.gz` for any 64-bit ARM board, such as the Rock 5B;
  - `bytehomedash-vX.Y.Z-pi5.tar.gz`, tuned for the Raspberry Pi 5.
- **The Home Assistant integration**, which HACS installs from the same release.
- **Release notes** covering both.

Keep the app and the integration on the **same release**. New app features often need the matching integration.

## Update

1. **Integration:** HACS shows an update for **ByteHomeDash**. Update it, then restart Home Assistant.
2. **App, on each screen:** connect to the screen from your computer ([[Installation]], step 3), then run:

   ```sh
   cd ~/src/bytehomedash && git pull
   sh device/install-app.sh            # latest release
   sh device/install-app.sh v0.12.0    # or a given one
   ```

   It picks the right build for the board, checks the download against the release's `SHA256SUMS`, stops the app, replaces it and starts it again. No Flutter SDK is needed on the board.

The installed version is in `~/bytehomedash/app-version`.

## Board setup changes

When a release changes the board setup, its notes say so: for example a new flutter-pi build, packages or services. Then re-run the setup:

```sh
cd ~/src/bytehomedash && git pull && cd device && sudo sh setup.sh
```

It's safe to re-run, and it skips what's already in place.
