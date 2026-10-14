# Hosting on Linux

Works on any 64-bit Linux (x86-64 or arm64): Ubuntu, Debian, Fedora, a NAS that runs Docker, or a cloud server. On a Raspberry Pi, see [Raspberry Pi](Raspberry-Pi).

## Option A: Docker (recommended)

### 1. Install Docker

The quickest way on most distributions is Docker's own install script:

```sh
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
```

Log out and back in (or reboot) so you can use `docker` without `sudo`. Check it works:

```sh
docker compose version
```

Prefer your distribution's packages? Follow <https://docs.docker.com/engine/install/> and make sure the **Compose plugin** is installed. On a NAS (Synology, Unraid, TrueNAS...), use its Docker / Container app and point it at the `docker-compose.yml` below.

### 2. Run the setup script

```sh
curl -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/setup.sh -o setup.sh && sh setup.sh
```

The script checks Docker is running, makes `~/brushfall` (or the folder you give it: `sh setup.sh /srv/brushfall`), picks a free port (8080 unless something else uses it), starts Brushfall and waits for it to wake up. Then it prints the address to open, a one-time **setup code** and the address for other devices at home. Open `http://localhost:8080/admin` (or `http://<this machine's address>:8080/admin` from another computer, if this one has no screen), type the code, name your world and make your admin account. Nothing to edit by hand, and it's safe to run again (it never replaces your settings in `.env`). Docker starts Brushfall again after a reboot by itself.

Want to read it first? Run just the part before `&&`, read `setup.sh` (`less setup.sh`), then run `sh setup.sh`. To do every step by hand, see [Prefer to do it by hand?](Quick-Start#prefer-to-do-it-by-hand). Lost the code? `cd ~/brushfall && docker compose exec brushfall brushfall setup-code`.

**Firewall:** if you use `ufw`, allow the port for your home network, e.g. `sudo ufw allow from 192.168.0.0/16 to any port 8080`.

## Option B: Download (no Docker)

The Linux download has everything Brushfall needs, Node.js included: nothing to install. Pick the file for your computer (`uname -m` tells you): **`x86_64`** → `linux-x64`, **`aarch64`** (Raspberry Pi 4/5 with 64-bit OS, other arm64 boards) → `linux-arm64`. It needs a 64-bit system from 2019 or later (glibc 2.28 or newer: Ubuntu 20.04, Debian 10, Fedora 29, any 64-bit Raspberry Pi OS, and later).

```sh
mkdir -p ~/brushfall && cd ~/brushfall
# Put the newest version number from https://github.com/Twelve47Studios/brushfall_release/releases here,
# without the "v" (for example 0.1.1-early.122), and your computer's kind: linux-x64 or linux-arm64
VERSION=
KIND=linux-x64
curl -fsSLO https://github.com/Twelve47Studios/brushfall_release/releases/download/v$VERSION/brushfall-$VERSION-$KIND.tar.gz
curl -fsSLO https://github.com/Twelve47Studios/brushfall_release/releases/download/v$VERSION/SHA256SUMS.txt
sha256sum --check --ignore-missing SHA256SUMS.txt
tar -xzf brushfall-$VERSION-$KIND.tar.gz
./start.sh
```

`sha256sum` should print `OK`. Leave the terminal open while people play, and press Ctrl+C to stop the server. Your world is saved in `~/brushfall/data`. **Never delete `data`.**

Then set up your world (once): open **http://localhost:8080/admin** on this computer to name your world, make your admin account and choose who may join. (On this computer no code is needed. From another device, use the one-time **setup code** the server window shows, or run `./brushfall setup-code`.) No desktop on this machine? Open `http://<this machine's address>:8080/admin` from another computer and type the setup code from the terminal.

On this wiki, `brushfall <command>` means `./brushfall <command>`, run in that folder (it runs the Node.js that came in the `runtime` folder). See [Command Line Tool](Command-Line-Tool) for every command.

**Already have Node.js 24?** `brushfall-server-$VERSION.tar.gz` is the same server without Node.js inside, for any computer. With it, type `node brushfall.mjs <command>` instead of `./brushfall <command>`; `./start.sh` uses your `node`.

### Run it as a service (download)

To start Brushfall with the computer and restart it if it stops, install it under `/opt/brushfall` and add a systemd service:

```sh
sudo useradd --system --create-home --home-dir /var/lib/brushfall brushfall
sudo mkdir -p /opt/brushfall
sudo tar -xzf brushfall-$VERSION-$KIND.tar.gz -C /opt/brushfall
sudo -u brushfall env DATA_DIR=/var/lib/brushfall /opt/brushfall/brushfall init --server-name "The Rivera Family Studio"
sudo -u brushfall env DATA_DIR=/var/lib/brushfall /opt/brushfall/brushfall admin create YourName
```

Save this as `/etc/systemd/system/brushfall.service` (e.g. `sudo nano /etc/systemd/system/brushfall.service`):

```ini
[Unit]
Description=Brushfall server
After=network.target

[Service]
User=brushfall
WorkingDirectory=/opt/brushfall
Environment=DATA_DIR=/var/lib/brushfall
# The launcher restarts Brushfall when asked (Studio Desk "Restart", updates) and installs updates.
ExecStart=/opt/brushfall/runtime/node brushfall-launcher.mjs
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```sh
sudo systemctl enable --now brushfall
systemctl status brushfall
```

Updates keep running on that same `runtime/node`. With the `brushfall-server` download (your own Node.js), use `ExecStart=/usr/bin/node brushfall-launcher.mjs` instead, or the path `which node` prints. Logs: `journalctl -u brushfall -f`.

## Checking your setup

Run `brushfall doctor` (Docker: `docker compose exec brushfall brushfall doctor`). More help: [Troubleshooting](Troubleshooting).
