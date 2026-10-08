# The Studio Desk (admin panel)

The Studio Desk is your world's control room. Open **`/admin`** on your server, for example **http://localhost:8080/admin**, and sign in with an admin, World Helper or Framer account. Each person sees only the tabs their role allows.

![The Studio Desk](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/studio-desk.png)

Use the **System / Paper / Ink** switch in the top bar for light or dark mode.

## Overview

"How's the world doing?" Who's playing right now, an update notice when a new version is ready, **What's new in Brushfall** (the release notes), and the **How hard is the server working?** card (memory, tick times, connections).

## Paintings

Brushfall's world is meant to be painted by the people who play in it. In the **Atelier**, players repaint faces, icons and textures. Nothing they paint appears in the world until a Framer or admin hangs it.

![Painting in the Atelier](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/atelier.png)

**Paintings waiting to be hung:** each painting is shown beside the art it would replace.

- **Hang It** puts it in the world for everyone right away. Nobody needs to reload.
- **Send Back** returns it to the artist, with an optional kind note ("Great start! Could the face be a bit bigger?").

**Hung paintings** (admins): every painting that has been hung, newest first, with a search box.

- **Put This Back** brings back an earlier hung version.
- **Reset to Original** returns that piece to the art Brushfall came with. The hung paintings stay listed, so you can put one back later.

Players see the change right away. Reviewing paintings together with your kids is a lovely thing to do.

## Reports

Everything players send with **Report a Problem**. Framers and World Helpers can see and sort bug, art and idea reports; reports about other players are for admins and World Helpers only.

- Mark a report **Looking into it**, **Fixed** or **Not planned**, and keep private notes. When you mark something **Fixed**, the player gets a little "thanks, that's fixed" message if they're online.
- **Copy as Markdown** or **Download Bundle** (everything, including the screenshot).
- **Send to the Brushfall team** for real Brushfall bugs. You see exactly what would be shared first (description, game version, device details, recent errors; never the player's name or the screenshot). It opens a pre-filled email in your own mail app, or, if `PUBLIC_ISSUES_URL` is set, a pre-filled issue on GitHub. Nothing is sent until you press Send / Submit.
- **Send Test Ping** checks your phone, Discord, Slack or email notifications (see [All Settings → Report notifications](All-Settings#report-notifications)).

From a terminal: `brushfall reports --status new`.

## Approvals

"Who's knocking?" When sign-ups need approval, new players wait here. **Approve** the people you know, **Turn Away** anyone you don't.

## Players

Search and filter everyone. Tap a name to see their heroes, chat and account, and to:

- change their role (Player, Framer, World Helper, Admin),
- mute, give a time out, kick or ban (with a reason that goes in the Log),
- set a chat limit, rename, **Reset Password** or **Turn Off 2-Step Sign-In**.

Each hero has its own buttons too: **Get Unstuck**, **Rename**, **Move to Account…**, **Gift…**, and **Make a Sprout** / **Make a Regular Hero** to switch Sprout mode on or off. A hero who is playing right now switches straight away: their big Sprout buttons appear (or go), they get a note in chat, and nobody is logged out. Sprout mode isn't available in Hardcore.

**Deleted heroes** can be found at the bottom.

## Invites

Make invite links with a QR code: how many people, when it expires, and an optional note. See [Inviting Your Family](Inviting-Your-Family).

## Families

Link a grown-up's account to a kid's account, so that parent can set the kid's limits in the game. See [Family and Kid Safety](Family-and-Kid-Safety).

## Message

Send a short message to everyone online (up to 280 characters): "Dinner in 10 minutes!"

## Backups

Your world is backed up every day automatically. See the list, press **Back Up Now**, and read how to restore. See [Backups](Backups).

## Server

- **Restart** in 5, 15 or 30 minutes. Players get a friendly heads-up and are saved first.
- **Events:** start a Double Inspiration (XP), Bonus Treasure or Cozy Weekend event for 2 hours up to 3 days.
- **Who's been painting:** recent activity.

## Hosting

"How people reach your world": the addresses and a **QR code** for devices at home, plus a **Safety checklist** that tells you what to fix before opening your world to the internet.

## Link

Realm Link: who's running the realm, each server's health and sync, hand-off, and pairing. See [Realm Link](Realm-Link).

## Log

The moderation log: every approval, mute, time out, role change and reset, so World Helpers' actions are easy to look back on.

## Settings

Change common settings without editing files. Everything else is shown read-only, with a note on where it lives (`.env` or `brushfall.config.json`). See [All Settings](All-Settings).

## My Account

Your password and **2-step sign-in** (strongly recommended for every admin and World Helper).

## Support

A preview of how the support links look to your players: small and quiet, on the sign-in screen and in the About panel. See [Supporting Brushfall](Supporting-Brushfall).
