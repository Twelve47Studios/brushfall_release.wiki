# Updating

Keeping Brushfall up to date is one button, and you don't have to remember to check.

## You'll see it in Studio Desk

When a new version is ready, a green strip shows up at the top of every Studio Desk page:

> **Brushfall 0.2.0 is ready** · What's new · **[Update now]** **[Update tonight at 4:00 AM]**

- **What's new** opens the release notes: new quests, fixes and so on.
- **Update now** gives anyone playing a 5-minute heads-up in the game, then updates and restarts. Players reconnect on their own.
- **Update right away** (the smaller button) skips the heads-up: players see one quick line ("The painters are giving the world a quick fresh coat. Back in a moment!") and are disconnected for a moment. Handy when nobody's playing. While a countdown runs, **Skip the wait** does the same.
- **Update tonight** does the same at night (4:00 AM unless you pick another time), while everyone's asleep.
- Changed your mind? While the countdown runs, click **Cancel**.

That's all. You don't need a terminal, and you don't download anything yourself.

## You'll hear about it in the game too

If you're an admin and you're playing when a new version turns up, Dab brings you a little card: **Update now**, **Update right away**, **What's new** or **Later**. Each admin sees it once per version. While an update is planned, a small chip by the menu says when, with a **Cancel** button.

If you set up report notifications (ntfy, Discord, Slack or email, see [All Settings](All-Settings#report-notifications)), you also get one ping for each new version.

## What Brushfall does for you

1. **Downloads** the new version and checks its fingerprint, so a broken or tampered download is refused.
2. **Backs up your world** first (you'll find the copy under **Backups**).
3. **Installs** the new version next to the old one and restarts.
4. **Checks the new version works.** If it doesn't start properly within a minute, Brushfall **goes back to the version you had, by itself**, and Studio Desk tells you what happened. Your world keeps running.

## Update automatically

Open **Studio Desk → Settings → Updates**, tick **Install updates automatically**, and pick a time. From then on, new versions install themselves at that time, with the same heads-up, backup and safety check. It's off until you turn it on.

## Channels: stable or early builds

In **Studio Desk → Settings → Updates**, **Get updates from** lets you choose:

- **Stable** (the default): tested releases. Best for most families.
- **Early builds (every change, may be rough)**: every change to Brushfall as soon as it's made. Their names look like `0.1.1-early.57`, and the banner says *"A new early build (abc1234) is ready"*. You get new things first, and now and then a rough edge. If an early build doesn't start properly, Brushfall goes back to the version you had, just like with stable updates.

Early builds come with their own **What's new**: the changes since the previous early build, in plain words.

Brushfall looks for new builds every 10 minutes on Early builds and every hour on Stable. Click **Check now** in the Updates card to look right away: it sees a new build within a minute of it being published.

The card also shows which version and build you're running, e.g. *"You're on Brushfall 0.1.1-early.57 (build abc1234)"*. When you switch channels, Brushfall checks the new channel right away.

Switching back to Stable doesn't downgrade you: you stay on your early build until a stable release newer than it comes out.

Prefer a setting file? `UPDATE_CHANNEL=early` in `.env` (Docker) or `"updateChannel": "early"` in `data/brushfall.config.json` sets the starting channel. A choice made in Studio Desk wins over it.

## Go back to the previous version

The same **Updates** card shows how the last update went. After an update it offers **Go back to Brushfall 0.1.0** (or whichever version you had before). Click it and the world restarts on the old version a moment later.

## Docker

Nothing extra to set up: updates install into your data volume and survive restarts. The usual command still works if you prefer it:

```sh
docker compose pull && docker compose up -d
```

Whichever is newer wins: if the image you pull is newer than the version Studio Desk installed, the image's version runs.

Want every early build in the image too? Set `BRUSHFALL_TAG=early`. Want to stay on one exact version? Set `BRUSHFALL_TAG=0.2.0` in `.env` and leave automatic updates off.

## Downloads (no Docker)

Start Brushfall the usual way: double-click `start.cmd` (Windows) or `start.command` (Mac), or run `./start.sh` (Mac and Linux). Those let Brushfall update itself. If you start the server file directly (`node brushfall-server.mjs`), Studio Desk can't update by itself and tells you so.

Updates replace Brushfall, not the Node.js that came in your download's `runtime` folder: every version keeps running on that same Node.js. To get a newer Node.js too, download the file for your computer again and unpack it over your folder (keep `data`).

Prefer a terminal? This does the same as **Update now**, without the countdown (Windows: `brushfall update`; the `brushfall-server` download: `node brushfall.mjs update`):

```sh
./brushfall update
```

## Coming from version 0.1.0?

Version 0.1.0 came before one-button updates, so update by hand **once**:

- **Docker:** in the folder with your `docker-compose.yml`, run `docker compose pull && docker compose up -d`.
- **Download:** stop the server, download the newest version from the [Releases page](https://github.com/Twelve47Studios/brushfall_release/releases), and unpack it over your Brushfall folder. Your `data` folder isn't in the download, so it's never overwritten. Then start Brushfall again.

After that, updates are one button.

### Bootstrapping a server from before the launcher

The same goes for any server started the old way: with `node brushfall-server.mjs`, from an older Docker image, or deployed by hand. Do **one last manual deploy** of the newest version (Docker: `docker compose pull && docker compose up -d`; download: unpack it over your folder and start it with `start.cmd`, `./start.sh` or `brushfall start`). Then check it's running the new version:

```sh
curl http://localhost:8080/api/health
```

You should see `"ok":true` and the new `"version"`. Studio Desk → Settings → Updates now shows the **Update** buttons. From here on, it's one button (or automatic).

## Two linked servers?

Update the server that's **standing by** first, then the one running the realm. While the versions differ, the link pauses with a note on the Link tab and picks up again by itself once both match.

## Something went wrong?

- **"Brushfall 0.2.0 didn't start properly, so Brushfall went back to 0.1.0 by itself"**: the new version didn't answer within a minute, so your world stayed on the old one. The message ends with **Why:** and the reason. Nothing is lost. Try again later, or [open an issue](https://github.com/Twelve47Studios/brushfall_release/issues/new/choose) and paste the reason.
- **"Couldn't check for updates right now"**: your server couldn't reach the internet, or GitHub was busy. Your world runs fine offline, and Brushfall checks again later.
- **The world looks wrong after an update**: click **Go back** in **Settings → Updates**. If you need to, restore the backup made just before the update (see [Backups](Backups)).

**Privacy:** the update check only asks "what's the newest version?" (it reads a small public file every hour on Stable, every 10 minutes on Early builds). It sends nothing about your server or your family.
