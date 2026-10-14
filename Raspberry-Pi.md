# Hosting on a Raspberry Pi

> **Where do I type these commands?** It depends on your setup (Docker, a download, or a Linux service). See [Command Line Tool](Command-Line-Tool).

A **Raspberry Pi 4 or 5 with 2 GB or more** runs a family server comfortably, quietly, and for very little electricity.

## What you need

- Raspberry Pi 4 or 5 (2 GB+ RAM) and its power supply.
- **64-bit Raspberry Pi OS** (Lite is fine). Older 32-bit Pis and 32-bit systems aren't supported.
- A good SD card, or better, a **USB SSD**. SD cards wear out over time; Brushfall's backups are small, but copy them elsewhere now and then (see [Backups](Backups)).
- A wired network cable is more reliable than Wi-Fi, if you can.

## 1. Set up the Pi

1. Use **Raspberry Pi Imager** (<https://www.raspberrypi.com/software/>) to write **Raspberry Pi OS (64-bit)** to the card or SSD.
2. In the Imager's settings (the gear / "Edit settings"), set a hostname such as `brushfall`, a username and password, your Wi-Fi if needed, and turn on **SSH**.
3. Start the Pi. From another computer, connect with:
   ```sh
   ssh yourname@brushfall.local
   ```
   (or plug in a keyboard and screen).

Check you're on 64-bit: `uname -m` should print `aarch64`.

## 2. Install Docker

```sh
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
sudo reboot
```

Reconnect after the reboot.

## 3. Run the setup script

```sh
curl -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/setup.sh -o setup.sh && sh setup.sh
```

The script checks Docker is running, makes `~/brushfall`, picks a free port (8080 unless something else uses it), starts Brushfall and waits for it to wake up (the first time takes a few minutes on a Pi). Then it prints a one-time **setup code** and the address to use from your other computer, for example `http://192.168.1.30:8080`. It's safe to run again: it never replaces your settings in `.env`.

On your other computer, open **http://brushfall.local:8080/admin** (or the address the script printed, with `/admin` on the end), type the code, name your world and make your admin account. Family at home join at the same address without `/admin`, and the Studio Desk's **Hosting** tab has a QR code for phones and tablets.

Want to read it first? Run just the part before `&&`, read `setup.sh` (`less setup.sh`), then run `sh setup.sh`. To do every step by hand, see [Prefer to do it by hand?](Quick-Start#prefer-to-do-it-by-hand).

## Tips

- **Give the Pi a fixed address** in your router's settings ("DHCP reservation"), so the address doesn't change.
- **Tailscale works great on a Pi** for playing from outside home: run `sh setup.sh --share` in your home folder. See [Playing From Outside Home](Playing-From-Outside-Home#the-easiest-way-the-setup-script-with-tailscale-funnel).
- Updating is the same as everywhere: one button in the Studio Desk, or `docker compose pull && docker compose up -d`. See [Updating](Updating).
- **Without Docker:** download `brushfall-<version>-linux-arm64.tar.gz` from the [Releases page](https://github.com/Twelve47Studios/brushfall_release/releases). It has Node.js inside, so there's nothing else to install: follow the [Linux download steps](Linux#option-b-download-no-docker) with `KIND=linux-arm64`. It needs the 64-bit Raspberry Pi OS (`uname -m` prints `aarch64`).
