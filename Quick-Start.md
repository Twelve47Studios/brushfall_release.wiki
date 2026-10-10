# Quick Start (Docker)

This gets a Brushfall world running on your computer in about 10 minutes. You'll copy and paste three or four commands, and that's it.

> **Not sure Docker is right for you?** See [Choosing a Setup](Choosing-a-Setup). For step-by-step help on your kind of computer, see [Windows](Windows), [macOS](macOS), [Linux](Linux) or [Raspberry Pi](Raspberry-Pi).

![A Brushfall world](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/hero.png)

## What you need

- A computer that's often switched on: a desktop, a laptop, a NAS, a Raspberry Pi 4/5, or a small cloud server. See [How big a computer do I need?](Choosing-a-Setup#how-big-a-computer-do-i-need)
- **Docker.** On Windows and macOS, install [Docker Desktop](https://docs.docker.com/get-docker/) and start it (look for the little whale icon). On Linux and Raspberry Pi, see the [Linux](Linux#1-install-docker) page.

## Step 1: Make a folder and get the two files

Open a terminal:

- **Windows:** press the Windows key, type `PowerShell`, press Enter.
- **macOS:** press Cmd+Space, type `Terminal`, press Enter.
- **Linux / Raspberry Pi:** open Terminal.

Copy and paste these lines (all of them at once is fine) and press Enter.

**macOS, Linux, Raspberry Pi:**

```sh
mkdir -p ~/brushfall && cd ~/brushfall
curl -fsSLO https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/docker-compose.yml
curl -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/.env.example -o .env
```

**Windows (PowerShell):**

```powershell
mkdir $HOME\brushfall; cd $HOME\brushfall
curl.exe -fsSLO https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/docker-compose.yml
curl.exe -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/.env.example -o .env
```

You now have a `brushfall` folder in your home folder with two files: `docker-compose.yml` (what to run) and `.env` (your settings).

## Step 2: Name your world

Open `.env` in a text editor:

- **Windows:** `notepad .env`
- **macOS:** `open -e .env`
- **Linux / Raspberry Pi:** `nano .env` (save with Ctrl+O, Enter, then Ctrl+X)

Change these lines:

```sh
SERVER_NAME=The Rivera Family Studio
```

and, to have your admin account made for you on the first start, remove the `#` at the start of these two lines and pick your own name (3 to 16 letters) and password (8 or more characters):

```sh
ADMIN_USERNAME=Parent
ADMIN_PASSWORD=pick-a-good-password
```

Leave `REGISTRATION=approval` as it is. It means new sign-ups wait until you say yes. Save the file.

## Step 3: Start it

```sh
docker compose up -d
```

The first time, Docker downloads Brushfall (a minute or two). When the command finishes, your world is running in the background. It starts again by itself when the computer restarts, as long as Docker is running.

## Step 4: Play!

Open **http://localhost:8080** in your browser. That's your world!

- The admin panel, the **Studio Desk**, is at **http://localhost:8080/admin**. Sign in with the admin name and password from Step 2. (You can now delete those two lines from `.env`.)
- **Other devices at home** (tablets, phones, laptops): open the Studio Desk, go to the **Hosting** tab and scan the QR code with the device's camera. Or type `http://<this computer's address>:8080`, for example `http://192.168.1.20:8080`.

> Your world is stored in a Docker volume called `brushfall-data`. It survives restarts and updates. Brushfall also [backs it up](Backups) every day.

## What next?

1. [Turn on HTTPS at home](Choosing-a-Setup#https-at-home) so phones and tablets can install Brushfall as an app.
2. [Invite your family](Inviting-Your-Family).
3. Set up [parent controls](Family-and-Kid-Safety) for the kids.
4. Want grandparents to play from their house? See [Playing From Outside Home](Playing-From-Outside-Home).

## Handy commands

Run these in your `brushfall` folder.

| What | Command |
|---|---|
| Is it running? | `docker compose ps` |
| See what it's doing | `docker compose logs -f brushfall` (Ctrl+C to stop watching) |
| Stop it | `docker compose down` |
| Start it again | `docker compose up -d` |
| Update to the newest version | **Update now** in the Studio Desk, or `docker compose pull` then `docker compose up -d` |
| Check everything is OK | `docker compose exec brushfall brushfall doctor` |

Every `brushfall <command>` on this wiki works with Docker as `docker compose exec brushfall brushfall <command>`. See [Command Line Tool](Command-Line-Tool) for every command.

Something not working? See [Troubleshooting](Troubleshooting).
