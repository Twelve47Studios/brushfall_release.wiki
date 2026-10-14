# Quick Start (Docker)

This gets a Brushfall world running on your computer in about 10 minutes. You paste **one line** into a terminal, and a setup script does the rest.

> **Not sure Docker is right for you?** See [Choosing a Setup](Choosing-a-Setup). For step-by-step help on your kind of computer, see [Windows](Windows), [macOS](macOS), [Linux](Linux) or [Raspberry Pi](Raspberry-Pi).

![A Brushfall world](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/hero.png)

## What you need

- A computer that's often switched on: a desktop, a laptop, a NAS, a Raspberry Pi 4/5, or a small cloud server. See [How big a computer do I need?](Choosing-a-Setup#how-big-a-computer-do-i-need)
- **Docker.** On Windows and macOS, install [Docker Desktop](https://docs.docker.com/get-docker/) and start it (look for the little whale icon). On Linux and Raspberry Pi, see the [Linux](Linux#1-install-docker) page.

## Step 1: Open a terminal

- **Windows:** press the Windows key, type `PowerShell`, press Enter.
- **macOS:** press Cmd+Space, type `Terminal`, press Enter.
- **Linux / Raspberry Pi:** open Terminal (or connect with `ssh`).

## Step 2: Run the setup script

Copy and paste this line and press Enter.

**macOS, Linux, Raspberry Pi:**

```sh
curl -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/setup.sh -o setup.sh && sh setup.sh
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/setup.ps1 -OutFile setup.ps1; powershell -ExecutionPolicy Bypass -File setup.ps1
```

The script talks you through it in plain words. It:

1. checks Docker is installed and running (and tells you what to do if not),
2. makes a `brushfall` folder in your home folder with two files: `docker-compose.yml` (what to run) and `.env` (your settings),
3. picks a free port, starting at 8080 (it tells you if 8080 was taken and which one it chose),
4. starts Brushfall and waits until your world is awake (the first time, Docker downloads it: a minute or two),
5. shows you the address to open, a one-time **setup code**, and the address family on your home Wi-Fi can use,
6. opens the address in your browser.

> **Like to read a script before you run it?** Good habit! Download it first with the part before `&&` (or before `;` on Windows), open `setup.sh` (or `setup.ps1`) in any text editor, then run the rest. It only touches the `brushfall` folder in your home folder (or the folder you give it, e.g. `sh setup.sh ~/games/brushfall`), and it's safe to run again: it never replaces your `.env`.

If your computer asks whether to allow incoming connections, choose **Allow**, or family can't join.

## Step 3: Make your world

The browser opens the **Studio Desk** (your admin panel) at **http://localhost:8080/admin** (or the port the script chose). Type the setup code from the script, give your world a name and make your own admin account. That's it: your world is running!

- **Other devices at home** (tablets, phones, laptops): use the address the script printed, for example `http://192.168.1.20:8080`. Or open the Studio Desk, go to the **Hosting** tab and scan the QR code with the device's camera.
- Lost the setup code? In your `brushfall` folder, run `docker compose exec brushfall brushfall setup-code`.
- It starts again by itself when the computer restarts, as long as Docker is running.

> Your world is stored in a Docker volume called `brushfall-data`. It survives restarts and updates. Brushfall also [backs it up](Backups) every day.

## Prefer to do it by hand?

The script only runs a few commands you can type yourself. In a terminal:

**macOS, Linux, Raspberry Pi:**

```sh
mkdir -p ~/brushfall && cd ~/brushfall
curl -fsSLO https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/docker-compose.yml
curl -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/.env.example -o .env
docker compose up -d
```

**Windows (PowerShell):**

```powershell
mkdir $HOME\brushfall; cd $HOME\brushfall
curl.exe -fsSLO https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/docker-compose.yml
curl.exe -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/.env.example -o .env
docker compose up -d
```

Then get the one-time setup code:

```sh
docker compose exec brushfall brushfall setup-code
```

Open **http://localhost:8080/admin**, type the code, name your world and make your admin account. There's nothing to edit in `.env` (if port 8080 is already used on your computer, change `BRUSHFALL_PORT=8080` in `.env` to a free one, like `8081`, and run `docker compose up -d` again).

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
