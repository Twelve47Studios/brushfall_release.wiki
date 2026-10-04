# Hosting on Windows

Works on Windows 10 and 11 (64-bit). Pick **one** of the two options. Docker is recommended because it starts by itself and updates with two commands.

## Option A: Docker (recommended)

### 1. Install Docker Desktop

1. Download **Docker Desktop for Windows** from <https://docs.docker.com/desktop/setup/install/windows-install/> and run the installer. Keep the default **Use WSL 2** option ticked.
2. Restart your computer if it asks.
3. Open **Docker Desktop** from the Start menu and accept its terms. Wait until it says the engine is running (the whale icon in the taskbar stops moving).
4. Optional but handy: in Docker Desktop, open **Settings → General** and tick **Start Docker Desktop when you sign in to your computer**, so your world comes back after a restart.

### 2. Get Brushfall and start it

Press the Windows key, type `PowerShell` and press Enter. Paste these lines and press Enter:

```powershell
mkdir $HOME\brushfall; cd $HOME\brushfall
curl.exe -fsSLO https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/docker-compose.yml
curl.exe -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/.env.example -o .env
notepad .env
```

Notepad opens your settings. Change `SERVER_NAME`, and remove the `#` in front of `ADMIN_USERNAME` and `ADMIN_PASSWORD` and fill them in (name: 3 to 16 letters, password: 8 or more characters). Save and close Notepad. Then:

```powershell
docker compose up -d
```

Open **http://localhost:8080**. The Studio Desk is at **http://localhost:8080/admin**.

### 3. Let other devices in

The first time, Windows may ask whether Docker Desktop can use the network. Click **Allow** (Private networks is enough for home). Then open the Studio Desk's **Hosting** tab and scan the QR code with a phone or tablet.

> **PowerShell tip:** older PowerShell doesn't understand `&&`. Where this wiki says `docker compose pull && docker compose up -d`, run `docker compose pull` and then `docker compose up -d`.

Next time you open PowerShell, go back to your folder first with `cd $HOME\brushfall`.

## Option B: Download (no Docker)

### 1. Install Node.js

Download the **Node.js 24 LTS** installer (".msi") from <https://nodejs.org> and run it with the default options.

### 2. Download Brushfall

1. Go to the [Releases page](https://github.com/Twelve47Studios/brushfall_release/releases) and download `brushfall-server-<version>.zip` from the newest release.
2. Right-click the zip, choose **Extract All…**, and extract it somewhere permanent, for example `C:\Brushfall`. (Not your Downloads folder, and not a folder that syncs to OneDrive.)

### 3. Set it up (once)

Open the `C:\Brushfall` folder, click the address bar, type `cmd` and press Enter. A terminal opens in that folder. Paste:

```bat
node brushfall.mjs init --server-name "The Rivera Family Studio"
node brushfall.mjs admin create YourName
```

The second command asks you to choose a password.

### 4. Start it

Double-click **`start.cmd`**. A black window opens: that's your server. Leave it open while people play, and close it to stop the server.

The first time, Windows asks whether Node.js can use the network. Click **Allow** (Private networks is enough for home).

Open **http://localhost:8080**. Your world is saved in the `data` folder inside `C:\Brushfall`. **Never delete `data`.** It's your family's whole world.

On this wiki, `brushfall <command>` means `node brushfall.mjs <command>`, run in that folder. See [Command Line Tool](Command-Line-Tool) for every command.

**Start Brushfall when Windows starts (optional):** press Windows+R, type `shell:startup` and press Enter, then right-click inside that folder → **New → Shortcut** and choose `C:\Brushfall\start.cmd`.

## Checking your setup

Run `brushfall doctor` (Docker: `docker compose exec brushfall brushfall doctor`). It checks the port, the data folder and disk space, and tells you what to fix. More help: [Troubleshooting](Troubleshooting).
