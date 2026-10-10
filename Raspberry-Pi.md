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

## 3. Get Brushfall and start it

```sh
mkdir -p ~/brushfall && cd ~/brushfall
curl -fsSLO https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/docker-compose.yml
curl -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/.env.example -o .env
nano .env
```

Change `SERVER_NAME`, and remove the `#` in front of `ADMIN_USERNAME` and `ADMIN_PASSWORD` and fill them in. Save with Ctrl+O, Enter, then exit with Ctrl+X.

```sh
docker compose up -d
```

The image works on the Pi as-is. Open **http://brushfall.local:8080** from any device at home (or use the Pi's address, e.g. `http://192.168.1.30:8080`). The Studio Desk is at `/admin`, and its **Hosting** tab has a QR code for phones and tablets.

## Tips

- **Give the Pi a fixed address** in your router's settings ("DHCP reservation"), so the address doesn't change.
- **Tailscale works great on a Pi** for playing from outside home. See [Playing From Outside Home](Playing-From-Outside-Home).
- Updating is the same as everywhere: one button in the Studio Desk, or `docker compose pull && docker compose up -d`. See [Updating](Updating).
- Without Docker, the [Linux download steps](Linux#option-b-download-no-docker) also work on a 64-bit Pi.
