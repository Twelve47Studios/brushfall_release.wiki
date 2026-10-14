# Backups

> **Where do I type these commands?** It depends on your setup (Docker, a download, or a Linux service). See [Command Line Tool](Command-Line-Tool).

Your whole world (accounts, heroes, paintings, reports) lives in one data folder, and Brushfall **backs it up automatically** every 24 hours while it runs, keeping the newest 7. Backups go into `backups/` inside the data folder.

Brushfall also makes one by itself before installing an update and before you delete an account in Studio Desk. Those, and the ones you make yourself, count toward the 7 too.

You can change that with `BACKUP_INTERVAL_HOURS` (`0` turns automatic backups off) and `BACKUP_KEEP`. See [All Settings](All-Settings).

## Back up now

- **Studio Desk:** **Backups → Back Up Now**.
- **Docker:** `docker compose exec brushfall brushfall backup`
- **Download:** `./brushfall backup` (Windows: `brushfall backup`)

Want to keep more this time? Add `--keep 10`.

Backing up is safe while people are playing. Do one before every update.

## See your backups

- **Studio Desk:** the **Backups** tab lists each file, its size and when it was made.
- **Docker:** `docker compose exec brushfall brushfall backups`
- **Download:** `./brushfall backups` (Windows: `brushfall backups`)

Files are named by date and time (in UTC, so it may be a few hours off your clock), like `brushfall-20261002-030000.db`. The command-line list also shows the `pre-restore-….db` copies described below.

## Restore a backup

Restoring first saves your current world as `pre-restore-….db`, so you can always undo. These copies are never deleted automatically; remove old ones yourself when you're sure.

Restoring is done with the command-line tool (Studio Desk can't restore, because the server has to be stopped).

**Docker:**

```sh
docker compose stop brushfall
docker compose run --rm brushfall brushfall restore brushfall-20261002-030000.db
docker compose up -d
```

**Download:** stop the server (close the `start.cmd` window, or Ctrl+C in Terminal), then (Windows: `brushfall restore …`; the `brushfall-server` download: `node brushfall.mjs restore …`):

```sh
./brushfall restore brushfall-20261002-030000.db
```

and start it again.

## Copy backups somewhere safe

Computers break and SD cards wear out. Now and then, copy your backups off the machine, to a USB stick or a cloud drive.

- **Docker:** this copies them into a `backups` folder next to your `docker-compose.yml`:
  ```sh
  docker compose cp brushfall:/data/backups ./backups
  ```
- **Download:** copy the `data/backups` folder in File Explorer / Finder.

**Keep backups private.** They contain everyone's accounts (and, on linked servers, the link secret). Don't share them, and never attach them to an issue.

## Moving to a new computer

1. Make a fresh backup and copy it to the new computer.
2. Set up Brushfall on the new computer (see [Quick Start](Quick-Start)) and start it once.
3. Put the backup where Brushfall can see it. **Docker:** while it's running, `docker compose cp brushfall-20261002-030000.db brushfall:/data/backups/`. **Download:** copy it into `data/backups`.
4. Restore it (see above), then copy your `.env` (Docker) or `data/brushfall.config.json` (download) across too.
