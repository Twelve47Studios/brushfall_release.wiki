# Hosting on macOS

Works on Macs with Apple silicon (M1 and newer) and Intel Macs. Pick **one** of the two options. Docker is recommended.

> **Keep the Mac awake.** A sleeping Mac can't host. In **System Settings → Energy** (or **Battery → Options** on a laptop), turn on **Prevent automatic sleeping when the display is off** while people play.

## Option A: Docker (recommended)

### 1. Install Docker Desktop

1. Download **Docker Desktop for Mac** from <https://docs.docker.com/desktop/setup/install/mac-install/>. Pick **Apple silicon** or **Intel** (Apple menu → **About This Mac** tells you which).
2. Open the downloaded file and drag Docker into **Applications**.
3. Open **Docker** from Applications and accept its terms. Wait for the whale icon in the menu bar to stop moving.
4. Optional: in Docker's **Settings → General**, turn on **Start Docker Desktop when you sign in**.

### 2. Get Brushfall and start it

Press Cmd+Space, type `Terminal` and press Enter. Paste these lines and press Enter:

```sh
mkdir -p ~/brushfall && cd ~/brushfall
curl -fsSLO https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/docker-compose.yml
curl -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/.env.example -o .env
open -e .env
```

TextEdit opens your settings. Change `SERVER_NAME`, and remove the `#` in front of `ADMIN_USERNAME` and `ADMIN_PASSWORD` and fill them in (name: 3 to 16 letters, password: 8 or more characters). Save and close TextEdit. Then:

```sh
docker compose up -d
```

Open **http://localhost:8080**. The Studio Desk is at **http://localhost:8080/admin**. To let tablets and phones join, open the Studio Desk's **Hosting** tab and scan the QR code.

Next time you open Terminal, go back to your folder first with `cd ~/brushfall`.

## Option B: Download (no Docker)

### 1. Install Node.js

Download the **Node.js 24 LTS** installer (".pkg") from <https://nodejs.org> and run it.

### 2. Download Brushfall

1. Go to the [Releases page](https://github.com/Twelve47Studios/brushfall_release/releases) and download `brushfall-server-<version>.zip` from the newest release.
2. Double-click it to unzip, and move the folder somewhere permanent, for example your home folder, renamed to `brushfall`.

### 3. Set it up (once) and start it

In Terminal:

```sh
cd ~/brushfall
node brushfall.mjs init --server-name "The Rivera Family Studio"
node brushfall.mjs admin create YourName
./start.sh
```

If you see "permission denied", run `sh start.sh` instead. If macOS asks whether "node" may accept incoming connections, click **Allow**.

Leave the Terminal window open while people play. Press Ctrl+C to stop the server.

Open **http://localhost:8080**. Your world is saved in the `data` folder inside `~/brushfall`. **Never delete `data`.**

On this wiki, `brushfall <command>` means `node brushfall.mjs <command>`, run in that folder. See [Command Line Tool](Command-Line-Tool) for every command.

## Checking your setup

Run `brushfall doctor` (Docker: `docker compose exec brushfall brushfall doctor`). More help: [Troubleshooting](Troubleshooting).
