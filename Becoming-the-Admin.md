# Becoming the Admin

> **Where do I type these commands?** It depends on your setup (Docker, a download, or a Linux service). See [Command Line Tool](Command-Line-Tool).

The admin is the grown-up in charge of the world: approving sign-ups, hanging paintings, handling reports, and keeping backups. You'll do all of that in the **Studio Desk** at `/admin` (see [Studio Desk](Studio-Desk)).

## Make your admin account

Pick **one** of these.

**Docker, before the first start:** set these two lines in `.env` (remove the `#`):

```sh
ADMIN_USERNAME=Parent
ADMIN_PASSWORD=pick-a-good-password
```

The account is made when the server starts, if that name is free. You can delete the two lines after your first sign-in.

**Docker, any time:**

```sh
docker compose exec brushfall brushfall admin create YourName
```

**Download, any time** (in your Brushfall folder; it works before or after the first start):

```sh
node brushfall.mjs admin create YourName
```

It asks you to choose a password. Names are 3 to 16 letters. Passwords are 8 or more characters.

Then open **http://localhost:8080/admin** and sign in.

## Roles

| Role | Can do |
|---|---|
| **Player** | Play the game |
| **Framer** | Play, review paintings from the Atelier (**Hang It** / **Send Back**), and sort bug, art and idea reports |
| **World Helper** | Everything a Framer can, plus approve sign-ups, mute, give time outs, kick, set chat limits, and read reports about players. Everything they do appears in the Studio Desk's **Log** |
| **Admin** | Everything: roles, bans, invites, families, messages, backups, updates, settings |

Framers, World Helpers and admins also get a **Studio** button in the game's menu, for hanging paintings, approving new players and more without leaving the game (see [Studio Desk](Studio-Desk#the-studio-in-the-game)).

Give someone a role in the Studio Desk (**Players** tab, tap their name, then **Make Framer**, **Make World Helper**, **Make Admin** or **Back to Player**), in the game's Studio (**Players & Roles**), or from a terminal:

```sh
brushfall admin promote Mia framer
brushfall admin promote Grandpa moderator   # "moderator" is the World Helper role
```

**Running the world with a partner?** Make them an Admin (or a Framer) too, so you can share the work. Until you do, the Studio Desk's Overview offers this with a **Pick a Player** button.

## Keep the admin account safe

- **Turn on 2-step sign-in:** Studio Desk → **My Account → Set Up 2-Step Sign-In**, then scan the code with an authenticator app (Google Authenticator, Microsoft Authenticator, 1Password...). Do this for every admin and World Helper, especially if your world is reachable from the internet.
- **Keep the admin account grown-up only.** Don't share the admin password with kids. Give older teens the Framer role for art instead.
- **Forgot your password?** Make a new admin with `brushfall admin create NewName`, sign in, then manage the old account in **Players**. Another admin can also reset it for you (Players → tap the player → **Reset Password**). You'll get a temporary password and choose a new one when you next sign in.
- **Locked out by 2-step sign-in?** Another admin can turn it off for you (Players → your name → **Turn Off 2-Step Sign-In**), or make a new admin from a terminal.
