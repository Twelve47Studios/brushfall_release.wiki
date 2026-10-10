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

### 2. Get Brushfall and start it

```sh
mkdir -p ~/brushfall && cd ~/brushfall
curl -fsSLO https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/docker-compose.yml
curl -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/.env.example -o .env
nano .env
```

Change `SERVER_NAME`, and remove the `#` in front of `ADMIN_USERNAME` and `ADMIN_PASSWORD` and fill them in. Save with Ctrl+O, Enter, then exit with Ctrl+X. Then:

```sh
docker compose up -d
```

Open **http://localhost:8080** (or `http://<this machine's address>:8080` from another device). Docker starts Brushfall again after a reboot by itself.

**Firewall:** if you use `ufw`, allow the port for your home network, e.g. `sudo ufw allow from 192.168.0.0/16 to any port 8080`.

## Option B: Download (no Docker)

You need **Node.js 24**. Use your distribution's packages if they offer version 24, or the instructions at <https://nodejs.org/en/download>. Check with `node --version`.

```sh
mkdir -p ~/brushfall && cd ~/brushfall
# Put the newest version number from https://github.com/Twelve47Studios/brushfall_release/releases here,
# without the "v" (for example 0.1.1-early.122)
VERSION=
curl -fsSLO https://github.com/Twelve47Studios/brushfall_release/releases/download/v$VERSION/brushfall-server-$VERSION.tar.gz
curl -fsSLO https://github.com/Twelve47Studios/brushfall_release/releases/download/v$VERSION/SHA256SUMS.txt
sha256sum --check --ignore-missing SHA256SUMS.txt
tar -xzf brushfall-server-$VERSION.tar.gz
node brushfall.mjs init --server-name "The Rivera Family Studio"
node brushfall.mjs admin create YourName
sh start.sh
```

`sha256sum` should print `OK`. Leave the terminal open while people play, and press Ctrl+C to stop the server. Your world is saved in `~/brushfall/data`. **Never delete `data`.**

On this wiki, `brushfall <command>` means `node brushfall.mjs <command>`, run in that folder. See [Command Line Tool](Command-Line-Tool) for every command.

### Run it as a service (download)

To start Brushfall with the computer and restart it if it stops, install it under `/opt/brushfall` and add a systemd service:

```sh
sudo useradd --system --create-home --home-dir /var/lib/brushfall brushfall
sudo mkdir -p /opt/brushfall
sudo tar -xzf brushfall-server-$VERSION.tar.gz -C /opt/brushfall
sudo -u brushfall env DATA_DIR=/var/lib/brushfall node /opt/brushfall/brushfall.mjs init --server-name "The Rivera Family Studio"
sudo -u brushfall env DATA_DIR=/var/lib/brushfall node /opt/brushfall/brushfall.mjs admin create YourName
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
ExecStart=/usr/bin/node brushfall-launcher.mjs
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```sh
sudo systemctl enable --now brushfall
systemctl status brushfall
```

If `node` lives somewhere else, change `ExecStart` to the path `which node` prints. Logs: `journalctl -u brushfall -f`.

## Checking your setup

Run `brushfall doctor` (Docker: `docker compose exec brushfall brushfall doctor`). More help: [Troubleshooting](Troubleshooting).
