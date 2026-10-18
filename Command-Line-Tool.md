# The command-line tool

Most things you'll ever need are in the **Studio Desk** (`http://your-server:8080/admin`). For the rest (making the first admin, backups from a script, checking a sick server), Brushfall comes with a small command-line tool called **`brushfall`**. Every install has it; how you *reach* it depends on how you set Brushfall up.

**Find your setup below, then use the commands at the bottom of this page.**

| Your setup | How you run a command |
|---|---|
| [Docker (Quick Start)](#docker-quick-start) | `docker compose exec brushfall brushfall <command>` |
| [Windows download](#windows-download) | `brushfall <command>` in the Brushfall folder (Command Prompt) |
| [macOS or Linux download](#macos-or-linux-download) | `./brushfall <command>` in the Brushfall folder |
| [Raspberry Pi](#raspberry-pi) | same as Linux |
| [Linux service (systemd)](#linux-service-systemd) | `sudo -u brushfall env DATA_DIR=/var/lib/brushfall /opt/brushfall/brushfall <command>` |
| `brushfall-server` download (your own Node.js 24) | `node brushfall.mjs <command>` in the Brushfall folder |

Not sure which one you have? If you started Brushfall with `docker compose up`, it's Docker. If you double-clicked `start.cmd` or `start.command`, or ran `./start.sh`, it's a download. A download with a `runtime` folder brought its own Node.js; without one, it's the `brushfall-server` download.

---

## Docker (Quick Start)

1. Open a terminal **in the folder that has your `docker-compose.yml`** (the one you ran `docker compose up -d` in).
2. Put `docker compose exec brushfall` in front of the command:

```sh
docker compose exec brushfall brushfall status
docker compose exec brushfall brushfall admin create YourName
docker compose exec brushfall brushfall backup
```

The first `brushfall` is the service name from `docker-compose.yml`, the second is the tool. Brushfall must be running (`docker compose up -d`) for `exec` to work.

**Restoring a backup** is the one exception, because the server has to be stopped first:

```sh
docker compose stop brushfall
docker compose run --rm brushfall brushfall restore <backup-file>
docker compose up -d
```

<details>
<summary>Started with plain <code>docker run</code> instead of Compose?</summary>

Use the container's name (`brushfall` if you followed the guide):

```sh
docker exec -it brushfall brushfall status
```
</details>

## Windows (download)

1. Open the folder where you unzipped Brushfall (the one with `start.cmd` and `brushfall.cmd`).
2. Click the folder's address bar, type `cmd`, and press **Enter**. A black window opens, already in the right folder.
3. Type commands with `brushfall` in front (that's `brushfall.cmd`, which runs the Node.js in the `runtime` folder):

```bat
brushfall status
brushfall admin create YourName
brushfall backup
```

In PowerShell instead, type `.\brushfall status`. With the `brushfall-server` download (your own Node.js), type `node brushfall.mjs status`.

Your world lives in the `data` folder next to `brushfall.mjs`. If you put it somewhere else, add `--data-dir "D:\Brushfall\data"` to each command.

## macOS or Linux (download)

1. Open **Terminal** and go to the Brushfall folder, for example:

```sh
cd ~/brushfall
```

2. Type commands with `./brushfall` in front (it runs the Node.js in the `runtime` folder):

```sh
./brushfall status
./brushfall admin create YourName
./brushfall backup
```

With the `brushfall-server` download (your own Node.js), type `node brushfall.mjs status` instead.

<details>
<summary>Tip: make <code>brushfall</code> work from anywhere</summary>

Add this line to `~/.zshrc` (macOS) or `~/.bashrc` (Linux), then open a new terminal:

```sh
alias brushfall='~/brushfall/brushfall'
```

Now `brushfall status` works in any folder.
</details>

## Raspberry Pi

Same as [Linux](#macos-or-linux-download). If you manage the Pi from another computer, connect first with `ssh pi@raspberrypi.local` (or your Pi's name), then `cd` to the Brushfall folder.

## Linux service (systemd)

If you set Brushfall up as a service ([Linux guide](Linux)), run commands as the service's user, with its data folder, so files keep the right owner:

```sh
sudo -u brushfall env DATA_DIR=/var/lib/brushfall /opt/brushfall/brushfall status
sudo -u brushfall env DATA_DIR=/var/lib/brushfall /opt/brushfall/brushfall backup
```

(`brushfall-server` download with your own Node.js: `node /opt/brushfall/brushfall.mjs` instead of `/opt/brushfall/brushfall`.)

(Change `/opt/brushfall` and `/var/lib/brushfall` if you used other folders.) To restore a backup, stop the service first: `sudo systemctl stop brushfall`, run `restore`, then `sudo systemctl start brushfall`.

---

## Commands

Write these after the prefix for your setup (for example `docker compose exec brushfall brushfall status`, `./brushfall status`, or `node brushfall.mjs status`).

| Command | What it does |
|---|---|
| `status` | Is it running? Version, accounts, admins, last backup, and whether an update is available |
| `doctor` | Checks this computer is ready to host and tells you what to fix |
| `init` | First-time setup: create the data folder and `brushfall.config.json` (`--server-name "Our Studio"`, `--profile family` or `community`, `--registration`, `--port`, `--public-url`, `--donate-url-host`; `--force` rewrites the settings file, never the world) |
| `start` | Start the server (the download's `start.cmd` and `./start.sh` do the same job) |
| `setup-code` | The one-time code for the setup page at `/admin`, until the first admin exists (then it says the server is already set up) |
| `admin create <name>` | Make an admin account. Asks for a password, or use `--password`. `--role framer` makes a Framer instead |
| `admin promote <name> <role>` | Change a role: `player`, `framer`, `moderator` or `admin` |
| `invite create` | Make an invite link and QR code. One use and 7 days unless you say otherwise: `--uses 5`, `--days 30`, `--note "Cousins"` (`0` = unlimited) |
| `backup` | Back up now (safe while the server runs). `--keep 10` keeps more |
| `backups` | List backups |
| `restore <file>` | Restore a backup (stop the server first; your current world is backed up first) |
| `update` | Install the newest version now and restart (`--check` to only look) |
| `reports` | Player reports, newest first (`--status new`, `--category bug`, `--limit 20`) |
| `logs` | The server log, newest last: starts, stops, warnings, crashes and players' game errors. Works with the server stopped. `--lines 500`, `--level warn` or `error`, `--search Pip`, `--follow` to keep watching. From another computer: `--server https://your.address --user YourAdminName` (asks for the password) |
| `unstuck <hero>` | Send a stuck hero back to the nearest Easel (`--realm pve` or `hardcore` if two heroes share the name) |
| `event start <kind>` | Start an event: `double_xp`, `bonus_loot` or `cozy_weekend` for 24 hours (`--hours 48`, up to a week). `event status` shows it, `event end` stops it |
| `link status` | Realm Link: linked servers and sync. Also `link pair`, `link handoff`, `link takeover` and `link leave` ([Realm Link](Realm-Link)) |
| `--help` | List every command and option |
| `--version` | Show the version |

`unstuck`, `event` and `link` talk to the running server, so Brushfall must be on (when it's off, `link status` shows what it last knew). `status`, `doctor`, `reports`, `logs` and `link status` also take `--json` for scripts.

**Something not working?** `doctor` is the best first step. Then see [Troubleshooting](Troubleshooting), or [ask for help](https://github.com/Twelve47Studios/brushfall_release/issues/new/choose) and paste what `status` says (it never includes passwords).
