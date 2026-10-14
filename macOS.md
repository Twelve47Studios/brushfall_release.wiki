# Hosting on macOS

Works on Macs with Apple silicon (M1 and newer) and Intel Macs. Pick **one** of the two options. Docker is recommended.

> **Keep the Mac awake.** A sleeping Mac can't host. In **System Settings → Energy** (or **Battery → Options** on a laptop), turn on **Prevent automatic sleeping when the display is off** while people play.

## Option A: Docker (recommended)

### 1. Install Docker Desktop

1. Download **Docker Desktop for Mac** from <https://docs.docker.com/desktop/setup/install/mac-install/>. Pick **Apple silicon** or **Intel** (Apple menu → **About This Mac** tells you which).
2. Open the downloaded file and drag Docker into **Applications**.
3. Open **Docker** from Applications and accept its terms. Wait for the whale icon in the menu bar to stop moving.
4. Optional: in Docker's **Settings → General**, turn on **Start Docker Desktop when you sign in**.

### 2. Run the setup script

Press Cmd+Space, type `Terminal` and press Enter. Paste this line and press Enter:

```sh
curl -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/setup.sh -o setup.sh && sh setup.sh
```

The script checks Docker is running, makes a `brushfall` folder in your home folder, picks a free port (8080 unless something else uses it), starts Brushfall and waits for it to wake up. Then it shows the address to open, a one-time **setup code** and the address family on your home Wi-Fi can use, and opens the Studio Desk in your browser. Type the code there, name your world and make your admin account. Nothing to edit by hand, and it's safe to run again (it never replaces your settings in `.env`).

If your Mac asks whether to allow incoming connections, choose **Allow**, or family can't join. To let tablets and phones join, open the Studio Desk's **Hosting** tab and scan the QR code.

Want to read it first? Run just the part before `&&`, open `setup.sh` with `open -e setup.sh`, then run `sh setup.sh`. To do every step by hand instead, see [Prefer to do it by hand?](Quick-Start#prefer-to-do-it-by-hand).

Next time you open Terminal, go back to your folder first with `cd ~/brushfall`.

## Option B: Download (no Docker)

The Mac download has everything Brushfall needs, Node.js included. There's nothing else to install.

### 1. Download Brushfall

1. Go to the [Releases page](https://github.com/Twelve47Studios/brushfall_release/releases) and, under **Assets** of the newest release, download the file for your Mac (Apple menu → **About This Mac** tells you which):
   - **Apple chip** (M1, M2, M3, M4...): `brushfall-<version>-macos-arm64.zip`
   - **Intel**: `brushfall-<version>-macos-x64.zip`
2. Safari unzips it by itself; otherwise double-click the zip. Move the folder somewhere permanent, for example your home folder (Finder → **Go → Home**), and rename it `brushfall`. (Not Downloads, Desktop or Documents: macOS asks extra permission questions for those.)

### 2. Start it

Double-click **`start.command`** in that folder. Terminal opens and shows your server. Leave that window open while people play; close it (or press Ctrl+C) to stop the server.

**The first time**, macOS stops it, because Brushfall's scripts aren't signed by an Apple developer yet (the Node.js inside is signed and notarized by the Node.js project). It's one-time:

1. macOS says **"start.command" Not Opened** ("Apple could not verify..."). Click **Done** (not Move to Trash).
2. Open **System Settings → Privacy & Security** and scroll down to **Security**. It says *"start.command" was blocked to protect your Mac*. Click **Open Anyway**.
3. Click **Open Anyway** once more and enter your Mac's password (or use Touch ID). Terminal opens and Brushfall starts.

After that, a double-click on `start.command` just starts it. (On older macOS, up to 14 Sonoma: right-click `start.command` → **Open** → **Open** does the same.) If macOS asks whether "node" may accept incoming connections, click **Allow**.

Your world is saved in the `data` folder inside `~/brushfall`. **Never delete `data`.**

### 3. Set up your world (once)

Open **http://localhost:8080/admin** on this computer to name your world, make your admin account and choose who may join. (On this computer no code is needed. From another device, use the one-time **setup code** the server window shows, or run `./brushfall setup-code`.)

Then open **http://localhost:8080** to play. Family on your home Wi-Fi join at the address the server window shows (or scan the QR code on the Studio Desk's **Hosting** tab).

On this wiki, `brushfall <command>` means `./brushfall <command>`, run in that folder. See [Command Line Tool](Command-Line-Tool) for every command.

**Already have Node.js 24?** The `brushfall-server-<version>.zip` download is the same server without Node.js inside. With it, start Brushfall with `sh start.sh` and type `node brushfall.mjs <command>` instead of `./brushfall <command>`.

## Checking your setup

Run `brushfall doctor` (Docker: `docker compose exec brushfall brushfall doctor`). More help: [Troubleshooting](Troubleshooting).
