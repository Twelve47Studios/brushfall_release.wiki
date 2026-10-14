# Hosting on Windows

Works on Windows 10 and 11 (64-bit). Pick **one** of the two options. Docker is recommended because it starts by itself and updates with two commands.

## Option A: Docker (recommended)

### 1. Install Docker Desktop

1. Download **Docker Desktop for Windows** from <https://docs.docker.com/desktop/setup/install/windows-install/> and run the installer. Keep the default **Use WSL 2** option ticked.
2. Restart your computer if it asks.
3. Open **Docker Desktop** from the Start menu and accept its terms. Wait until it says the engine is running (the whale icon in the taskbar stops moving).
4. Optional but handy: in Docker Desktop, open **Settings → General** and tick **Start Docker Desktop when you sign in to your computer**, so your world comes back after a restart.

### 2. Run the setup script

Press the Windows key, type `PowerShell` and press Enter. Paste this line and press Enter:

```powershell
irm https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/setup.ps1 -OutFile setup.ps1; powershell -ExecutionPolicy Bypass -File setup.ps1
```

The script checks Docker is running, makes a `brushfall` folder in your home folder, picks a free port (8080 unless something else uses it), starts Brushfall and waits for it to wake up. Then it shows the address to open, a one-time **setup code** and the address family on your home Wi-Fi can use, and opens the Studio Desk in your browser. Type the code there, name your world and make your admin account. Nothing to edit by hand, and it's safe to run again (it never replaces your settings in `.env`).

Want to read it first? Run just the part before the `;`, open `setup.ps1` in Notepad, then run the rest. To do every step by hand instead, see [Prefer to do it by hand?](Quick-Start#prefer-to-do-it-by-hand).

### 3. Let other devices in

The first time, Windows may ask whether Docker Desktop can use the network. Click **Allow** (Private networks is enough for home), or family can't join. Then open the Studio Desk's **Hosting** tab and scan the QR code with a phone or tablet.

> **PowerShell tip:** older PowerShell doesn't understand `&&`. Where this wiki says `docker compose pull && docker compose up -d`, run `docker compose pull` and then `docker compose up -d`.

Next time you open PowerShell, go back to your folder first with `cd $HOME\brushfall`.

## Option B: Download (no Docker)

The Windows download has everything Brushfall needs, Node.js included. There's nothing else to install.

### 1. Download Brushfall

1. Go to the [Releases page](https://github.com/Twelve47Studios/brushfall_release/releases) and, under **Assets** of the newest release, download **`brushfall-<version>-windows-x64.zip`**.
2. Optional, saves two warnings later: right-click the zip → **Properties**, tick **Unblock** at the bottom (if it's there) and click **OK**.
3. Right-click the zip, choose **Extract All…**, and extract it somewhere permanent, for example `C:\Brushfall`. (Not your Downloads folder, and not a folder that syncs to OneDrive.) Don't run anything from inside the zip without extracting it first: Windows would run it from a temporary folder.

### 2. Start it

Double-click **`start.cmd`**. A black window opens: that's your server. Leave it open while people play, and close it to stop the server.

**The first time**, Windows may ask two things (Brushfall's scripts aren't signed yet; the Node.js inside is, by the Node.js project):

- A blue box, **"Windows protected your PC"**: click **More info**, check it says `start.cmd`, then click **Run anyway**. (Or an "Open File – Security Warning" box: click **Run**.) You won't see this again for that file, or at all if you ticked **Unblock** above.
- **"Windows Defender Firewall has blocked some features of Node.js JavaScript Runtime"**: tick **Private networks** and click **Allow access**, so phones and tablets at home can join.

Your world is saved in the `data` folder inside `C:\Brushfall`. **Never delete `data`.** It's your family's whole world.

### 3. Set up your world (once)

Open **http://localhost:8080/admin** on this computer to name your world, make your admin account and choose who may join. (On this computer no code is needed. From another device, use the one-time **setup code** the server window shows, or run `brushfall setup-code`.)

Then open **http://localhost:8080** to play. Family on your home Wi-Fi join at the address the server window shows (or scan the QR code on the Studio Desk's **Hosting** tab).

On this wiki, `brushfall <command>` means exactly that, typed in a terminal in that folder (open the `C:\Brushfall` folder, click the address bar, type `cmd` and press Enter; `brushfall` is `brushfall.cmd` there, and it runs the Node.js in the `runtime` folder). See [Command Line Tool](Command-Line-Tool) for every command.

**Already have Node.js 24?** The `brushfall-server-<version>.zip` download is the same server without Node.js inside, for any computer. With it, type `node brushfall.mjs <command>` instead of `brushfall <command>`.

**Start Brushfall when Windows starts (optional):** press Windows+R, type `shell:startup` and press Enter, then right-click inside that folder → **New → Shortcut** and choose `C:\Brushfall\start.cmd`.

## Checking your setup

Run `brushfall doctor` (Docker: `docker compose exec brushfall brushfall doctor`). It checks the port, the data folder and disk space, and tells you what to fix. More help: [Troubleshooting](Troubleshooting).
