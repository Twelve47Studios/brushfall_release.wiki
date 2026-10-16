# The Studio Desk (admin panel)

The Studio Desk is your world's control room. Open **`/admin`** on your server, for example **http://localhost:8080/admin**, and sign in with an admin, World Helper or Framer account. Each person sees only the tabs their role allows.

![The Studio Desk](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/studio-desk.png)

The top bar keeps every section in sight, on any screen size:

- **Overview**, **Paintings** and **Reports** sit on the bar itself.
- **People**: Approvals, Players, Invites and Families.
- **World**: Message, First Hour and Log.
- **Server**: Settings, Hosting, Restarts & Events, Backups and Link.
- **Your name** (top right): My Account, Support, the **System / Paper / Ink** switch for light or dark mode, and Sign Out.

A number on a menu shows what's waiting inside it, such as sign-ups to approve.

| Role | Tabs they see |
|---|---|
| **Framer** | Paintings, Reports (not reports about other players), My Account |
| **World Helper** | The Framer's tabs, plus Approvals, Players and reports about other players |
| **Admin** | Everything |

## The Studio in the game

Staff don't have to leave the game for the everyday jobs. Framers, World Helpers and admins get a **Studio** button in the game's menu (or press the `\` key; you can change it in Settings → Controls). A little number on it shows what's waiting for you.

- **Paintings** (Framers and up): one painting at a time, the old art beside the new one. **Hang It**, or **Send Back** with a kind reason ("Fill the whole shape", "Bolder colors"...) and an optional note. **Previous** and **Next** move through the queue.
- **New Players** (World Helpers and admins): sign-ups waiting for you, with where they came from (an invite, or a family account a grown-up made). **Approve** or **Turn Away**.
- **Players & Roles** (admins): find someone and change their role.
- **Server** (admins): the version, updates, and restarts in 5, 15 or 30 minutes.

Each tab has a **More in the Studio Desk** link for everything else.

On a world the internet can reach, New Players, Players & Roles and Server need 2-step sign-in. Until you set it up they show a **Set Up 2-Step Sign-In** button, which opens the setup in the Studio Desk. Paintings works either way.

## Overview

"How's the world doing?" (admins). Who's painting right now, an update notice when a new version is ready, **What's new in Brushfall** (the release notes), and the **How hard is the server working?** card (memory, tick times, connections). Until you have a second Admin or Framer, it also suggests sharing the work: **Pick a Player**.

## Paintings

Brushfall's world is meant to be painted by the people who play in it. In the **Atelier**, players repaint faces, icons and textures. Nothing they paint appears in the world until a Framer, World Helper or admin hangs it.

![Painting in the Atelier](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/atelier.png)

**Paintings waiting to be hung:** each card shows **In the world now** (the art everyone sees today) beside the **New painting**, with the artist's name and their note, if they left one. If you painted it yourself, "In the world now" still shows what everyone else sees, not your own waiting painting.

- **Hang It** puts it in the world for everyone right away. Nobody needs to reload. You can add a note for the artist ("Love the colors!").
- **Send Back** returns it to the artist, with an optional kind note ("Great start! Could the face be a bit bigger?").

Grown-ups can also hang or send back their own child's paintings from the game's Family panel (see [Family and Kid Safety](Family-and-Kid-Safety#paintings-waiting)).

**Hung paintings** (admins): every painting that has been hung, newest first, with a search box.

- **Put This Back** brings back an earlier hung version.
- **Reset to Original** returns that piece to the art Brushfall came with. The hung paintings stay listed, so you can put one back later.

Players see the change right away. Reviewing paintings together with your kids is a lovely thing to do.

## Reports

Everything players send with **Report a Problem**. Framers and World Helpers can see and sort bug, art and idea reports; reports about other players are for admins and World Helpers only.

- Mark a report **Looking into it**, **Fixed** or **Not planned**, and keep private notes. When you mark something **Fixed**, the player gets a little "thanks, that's fixed" message if they're online.
- **Copy as Markdown** or **Download Bundle** (everything, including the screenshot).
- **Send to the Brushfall team** (admins) for real Brushfall bugs. You see exactly what would be shared first (description, game version, device details, recent errors; never the player's name or the screenshot). It opens a pre-filled email in your own mail app. If `PUBLIC_ISSUES_URL` is set, there's also **Open a public issue instead**. Nothing is sent until you press Send / Submit. Reports about other players can't be sent: they always stay on your server.
- **Send Test Ping** (admins) checks your phone, Discord, Slack or email notifications (see [All Settings → Report notifications](All-Settings#report-notifications)).

From a terminal: `brushfall reports --status new`.

## Approvals

"Who's knocking?" (World Helpers and admins). When sign-ups need approval, new players wait here, including kids' accounts a grown-up made in the game. **Approve** the people you know, **Turn Away** anyone you don't.

## Players

Search and filter everyone (by role, status, or who's online now). Tap a name to see their heroes, play time, chat and account, and to:

- change their role in one tap (**Make Framer**, **Make World Helper**, **Make Admin**, **Back to Player**; admins),
- **Mute**, **Time Out** or **Kick** (World Helpers and admins), or **Ban** (admins), with a reason that goes in the Log,
- set a chat limit (a child's grown-ups can make chat stricter than yours, never looser),
- choose **Show me around** (whether Dab, the friendly helper, pops up with tips; admins),
- **Rename Account**, **Reset Password** (they get a temporary password to change at their next sign-in), **Turn Off 2-Step Sign-In** or **Delete Account** (a backup is made first; admins).

Each hero has its own buttons too (admins): **Get Unstuck**, **Rename**, **Move to Account…**, **Gift…**, **First Hour** (see below), and **Make a Sprout** / **Make a Regular Hero**.

### Making a hero a Sprout

A Sprout is a hero for a young child: it follows its grown-up, never has to start over, and gets big, simple buttons. Press **Make a Sprout** under the hero. A hero who is playing right now switches straight away: their big Sprout buttons appear (or go), they get a note in chat, and nobody is logged out. **Make a Regular Hero** switches it back. Sprout mode isn't available in Hardcore.

**Deleted heroes** wait at the bottom for 30 days. Press **Bring Back** to restore one.

## Invites

Make invite links with a QR code: how many people, when it expires, and an optional note. See [Inviting Your Family](Inviting-Your-Family).

## Families

Every family, with each kid's settings: chat, play time (and **+15 min today**), quiet hours, each Sprout hero's **reading** and **help**, **Show me around**, following a grown-up and asking a grown-up before painting. A kid with several grown-ups shows under each of them, with all their grown-ups named. To link a grown-up and a kid, type both account names and press **Link** (a kid can have up to 6 grown-ups). **Unlink** takes that grown-up off the kid; on a kid's last grown-up it offers **Make Grown-Up Account** instead, so the kid's account stands on its own (a child is never left without a grown-up otherwise). Closing an account that is some child's only grown-up is refused until you do one of those. See [Family and Kid Safety](Family-and-Kid-Safety).

## First Hour

How new heroes' first hour is going on your server: how soon the first fight, the first hand-in and each level came, and where first sessions most often end. For one hero, open **Players**, tap the account and press **First Hour** under the hero to see their first hour as a strip of painted pictures. It all stays on your server and is never sent anywhere.

## Message

Send a short message to everyone online (up to 280 characters): "Dinner in 10 minutes!"

## Backups

Your world is backed up every day automatically. See the list, press **Back Up Now**, and read how to restore. See [Backups](Backups).

## Restarts & Events

- **Restart** in 5, 15 or 30 minutes. Players get a friendly heads-up and are saved first.
- **Events:** start a Double Inspiration (XP), Treasure Trove or Cozy Weekend event for 2 hours up to 3 days.
- **Who's been painting:** recent activity.

## Hosting

"How people reach your world": the addresses and a **QR code** for devices at home, plus a **Safety checklist** that tells you what to fix before opening your world to the internet.

## Link

Realm Link: who's running the realm, each server's health and sync, hand-off, and pairing. See [Realm Link](Realm-Link).

## Log

The moderation log (admins): every approval, mute, time out, role change and reset, so World Helpers' actions are easy to look back on.

## Settings

Change common settings without editing files, then press **Save Changes**: world name, welcome message, who can join, the sign-up puzzle, default chat, players per realm, day length, join notices ("Mia picked up a brush!") and the tea-break check-in. Most take effect right away. A setting fixed in your `.env` shows a painted lock: to change it here instead, delete that line from `.env` and restart. Everything else is shown read-only, with a note on where it lives (`.env` or `brushfall.config.json`). The **Updates** card is here too: check for updates, update now, pick a time at night for updates to install, or go back to the version before. See [All Settings](All-Settings).

## My Account

Under your name, top right. **2-step sign-in** (required for every admin and World Helper on a world the internet can reach, for everything but hanging paintings; recommended everywhere else): **Set Up 2-Step Sign-In**, then scan the code with an authenticator app.

## Support

Under your name, top right. A preview of how the support links look to your players: small and quiet, on the sign-in screen and in the About panel. See [Supporting Brushfall](Supporting-Brushfall).
