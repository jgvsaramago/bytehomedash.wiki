This guide takes you from a new board to a working screen, step by step. You don't need to be a programmer: you'll copy a few commands and fill in a settings file. Plan for about an hour, most of it waiting while things install.

More technical detail on every step is in [`device/README.md`](https://github.com/jgvsaramago/bytehomedash/blob/main/device/README.md).

## Before you start

You need:

- **A board:** a Raspberry Pi 5 or a Radxa Rock 5B, with its power supply (5 V / 5 A USB-C, such as the official Raspberry Pi 5 one) and a heatsink or case with a fan.
- **A microSD card** of 16 GB or more, and a way to plug it into your computer.
- **A touch monitor**, connected to the board with an HDMI cable (on the Rock 5B, use the port labelled **HDMI0**) and a USB cable for touch. See [[Hardware]].
- **A network connection** for the board: a network cable, or Wi-Fi on the Raspberry Pi.
- **A computer** (Windows, Mac or Linux) on the same network.
- **Home Assistant** with [HACS](https://hacs.xyz/docs/use/) installed. If you don't have HACS yet, follow its guide first.

### Three things you'll see in this guide

- **Terminal:** a window where you type commands. On a Mac it's the *Terminal* app; on Windows, *Terminal* or *PowerShell* (search for it in the Start menu).
- **SSH:** a way to type commands on the board from your computer, through the network. You start it from the terminal with `ssh`.
- **Command:** a line of text in a grey box, like `sudo reboot`. Copy it, paste it into the terminal and press Enter. When a command asks for a password, type it (nothing shows while you type) and press Enter.

## Step 1: Prepare Home Assistant

Do this part in your web browser.

1. **Install the integration.** Click this button, which opens ByteHomeDash in HACS in your Home Assistant, then click **Download**:

   [![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=jgvsaramago&repository=bytehomedash&category=integration)

   If the button doesn't work: in HACS, open the menu (⋮) → *Custom repositories*, add `https://github.com/jgvsaramago/bytehomedash` with the type *Integration*, then search for **ByteHomeDash** and download it.
2. **Restart Home Assistant:** *Settings → System →* the power button at the top right *→ Restart Home Assistant*.
3. **Add the integration:** click this button, or go to *Settings → Devices & services → Add integration* and search for **ByteHomeDash**. There's nothing to fill in.

   [![Open your Home Assistant instance and start setting up ByteHomeDash.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=bytehomedash)
4. **Check what it picked:** open **ByteHomeDash** in the sidebar. It has already filled in your family, calendars, lists, rooms and so on with its best guesses. You can adjust them now or later ([[Home Assistant integration]]).
5. **Create a token for the screen.** The screen uses it to talk to Home Assistant:
   1. Click your name at the bottom of the sidebar, then the **Security** tab.
   2. Under *Long-lived access tokens*, click **Create token**, name it (for example "Kitchen screen") and click OK.
   3. **Copy the token and keep it somewhere safe for now.** Home Assistant shows it only once.
6. **Note your Home Assistant address,** the one you type in the browser, for example `http://homeassistant.local:8123` or `http://192.168.1.10:8123`.

## Step 2: Put the operating system on the board

The screen needs a "Lite" or "Minimal" system, without a desktop: the app draws straight to the display.

### Raspberry Pi 5

1. On your computer, install **[Raspberry Pi Imager](https://www.raspberrypi.com/software/)** and open it.
2. Choose the device **Raspberry Pi 5**, the operating system **Raspberry Pi OS (other) → Raspberry Pi OS Lite (64-bit)**, and your microSD card.
3. When it offers to **customise the settings**, say yes and set:
   - **Hostname:** a name for this screen, for example `dashboard-kitchen`.
   - **Username and password:** choose them and write them down.
   - **Wi-Fi:** your network and password, if you're not using a cable.
   - **Services:** turn on **SSH** with password authentication.
4. Write the card, put it in the board, connect the monitor and network, and power it on. Give it a few minutes the first time.

### Radxa Rock 5B

1. On your computer, install **[Armbian Imager](https://imager.armbian.com)**, Armbian's own flasher, and open it.
2. Choose the board **Radxa ROCK 5B**, the image **Debian Trixie Minimal** with the **current** kernel, and your microSD card, then write it. Don't pick the *vendor* (Rockchip) kernel: its graphics driver doesn't work well with the app.

   Prefer to download the image yourself? Get it from Armbian's [Rock 5B page](https://www.armbian.com/rock-5b/) and write it with [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (*Choose OS → Use custom*) or [balenaEtcher](https://etcher.balena.io/).
3. Put the card in the board, connect the monitor and a **network cable**, and power it on.
4. Find the board's address: look for a new device in your router's list of connected devices, or connect a USB keyboard and read the address on the monitor.
5. Connect from your computer's terminal (use the address you found):

   ```sh
   ssh root@192.168.1.50
   ```

   The first password is `1234`. Armbian then asks you to choose a new root password, and to **create your own user**: write down its name and password, and use that user from now on.
6. **Optional: move the system to an NVMe drive** (faster and more reliable than a microSD card). With the drive fitted, run `sudo armbian-install`, choose *Boot from SPI – system on SATA, USB or NVMe*, pick the NVMe, then **Boot from SPI/MTD flash**. It stays at about 95% for several minutes: **don't turn the board off while it runs.** Then power off, remove the microSD card and power on. Without an NVMe drive, you can keep using the microSD card.

## Step 3: Connect to the board

From your computer's terminal, connect with the user you created (replace the user name and the screen's name):

```sh
ssh myuser@dashboard-kitchen.local
```

If the name doesn't work, use the board's address instead, for example `ssh myuser@192.168.1.50`. **On the Rock 5B, use the address** for now: the name only works once the setup (step 4) has run. The first time, type `yes` when it asks whether to trust the board.

Every command from here on runs on the board, in this SSH window.

**Rock 5B only:** give the screen its name now (Raspberry Pi Imager already did it on the Pi):

```sh
sudo hostnamectl hostname dashboard-kitchen
```

Then, on either board, let the app restart and shut down the board without asking for a password (the screen's *Restart* and *Shut down* buttons need this):

```sh
echo "$USER ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/$USER
```

## Step 4: Run the setup

Copy these three lines, one at a time:

```sh
sudo apt update && sudo apt install -y git
git clone https://github.com/jgvsaramago/bytehomedash.git ~/src/bytehomedash
cd ~/src/bytehomedash/device && sudo sh setup.sh
```

The setup installs everything the screen needs: the system packages, the program that draws the app on the display, the boot screen, monitor brightness control, sound, the voice assistant (switched on only if a reSpeaker is plugged in, see [[Voice assistant]]), and the app itself.

**It takes a while** (part of it is built on the board). It's finished when the last line says `== done`. If it stops with an error, run the last line again: the setup is safe to repeat, and skips what's already done.

## Step 5: Fill in the settings

The settings file tells the screen where your Home Assistant is. Open it in a simple text editor:

```sh
sudo nano /etc/bytehomedash.env
```

Every setting is already there, turned off with a `#` at the start of the line. To use one, **delete the `#`** and write the value after the `=`. Use the arrow keys to move around.

Turn on and fill in these two (with your own address and the token from step 1):

```sh
HA_URL=http://homeassistant.local:8123
HA_TOKEN=paste-the-long-token-here
```

**Optional:** if you use MQTT in Home Assistant (for example the Mosquitto add-on), also fill in `MQTT_HOST`, `MQTT_USERNAME` and `MQTT_PASSWORD`. The screen then appears as a device in Home Assistant, with its brightness, on/off and theme. Leave the intercom lines alone unless you have a Hikvision intercom ([[Intercom]]).

To save: press **Ctrl+O**, then **Enter**. To close the editor: **Ctrl+X**.

## Step 6: Restart the board

```sh
sudo reboot
```

You'll see the boot screen with a progress bar, then the app.

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/boot.png" width="24%" alt="The boot screen"></p>

 Within a few seconds it shows your calendar, the house and so on. If it doesn't, see [[Troubleshooting]].

The screen follows Home Assistant's language. To choose another, tap the clock at the top to open *Settings*.

## What next

- **Adjust what the screen shows** in the ByteHomeDash panel in Home Assistant ([[Home Assistant integration]]).
- **Voice assistant:** plug in a reSpeaker, run the setup again (step 4, last line), add the screen to Home Assistant and **give your conversation agent the ByteHomeDash tools** ([[Voice assistant]]); without the tools, the assistant can't plan meals, open Cooking mode or know who is speaking.
- **Intercom:** a Hikvision door station, now or later ([[Intercom]]).
- **More screens:** repeat steps 2 to 6 with another name. Every screen shares the same settings and family data.
- **Updates:** see [[Updating]].

**Advanced:** the setup has options, such as a specific app version or the intercom network. See [[Configuration]].
