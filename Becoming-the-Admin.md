# Becoming the Admin

> **Where do I type these commands?** It depends on your setup (Docker, a download, or a Linux service). See [Command Line Tool](Command-Line-Tool).

The admin is the grown-up in charge of the world: approving sign-ups, hanging paintings, handling reports, and keeping backups. You'll do all of that in the **Studio Desk** at `/admin` (see [Studio Desk](Studio-Desk)).

## Make your admin account

A new server sets itself up in the browser. Open **`/admin`** (for example **http://localhost:8080/admin**) and you get the setup page: name your world, make your admin account and choose who may join. That's all; there's no file to edit.

**The setup code.** So nobody else on your network (or the internet) can claim a fresh server first, the setup page asks for a one-time code like `K7QM-3XDP`:

- **The setup script** prints it.
- **Docker:** in your Brushfall folder, run `docker compose exec brushfall brushfall setup-code`.
- **A download:** it's in the window Brushfall runs in, or run `./brushfall setup-code` (Windows: `brushfall setup-code`). On the computer Brushfall runs on, **http://localhost:8080/admin** needs no code at all.

The code works once: after setup it's gone, and the page becomes the normal sign-in. Until setup is done, nobody can sign up in the game from another device.

Names are 3 to 16 letters. Passwords are 8 or more characters, and an admin password can't be one of the examples from our guides (like `change-me-please`) or one of the most common passwords.

**Setting up without a browser** (scripts, automated installs): set `ADMIN_USERNAME` and `ADMIN_PASSWORD` in `.env` before the first start (the account is made when the server starts, if that name is free; delete the two lines after your first sign-in), or make the account from a terminal any time:

```sh
docker compose exec brushfall brushfall admin create YourName   # Docker
./brushfall admin create YourName                              # a download (Windows: brushfall admin create YourName)
```

It asks you to choose a password.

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

- **2-step sign-in:** Studio Desk → your name (top right) → **My Account → Set Up 2-Step Sign-In**, then scan the code with an authenticator app (Google Authenticator, Microsoft Authenticator, 1Password...). On a world the internet can reach (a public `PUBLIC_URL`), it's **required** for every admin and World Helper: the Studio Desk asks you to set it up before anything else, and it stays on. On a home-network world it's optional but still a good idea.
- **Keep the admin account grown-up only.** Don't share the admin password with kids. Give older teens the Framer role for art instead.
- **Forgot your password?** Make a new admin with `brushfall admin create NewName`, sign in, then manage the old account in **Players**. Another admin can also reset it for you (Players → tap the player → **Reset Password**). You'll get a temporary password and choose a new one when you next sign in.
- **Locked out by 2-step sign-in?** Another admin can turn it off for you (Players → your name → **Turn Off 2-Step Sign-In**), or make a new admin from a terminal.
