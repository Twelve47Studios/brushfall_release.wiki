# All Settings

Most families only ever change `SERVER_NAME` and maybe `REGISTRATION`. Everything else has a sensible default.

## Where settings go

- **Docker:** only the settings listed under `environment:` in `docker-compose.yml` reach the server. `DAY_CYCLE_MINUTES`, `JOIN_NOTICES`, `CHECKINS`, `PARENTS_HANG_CHILD_ART` and `HTTP_PORT` joined that list in October 2026: if setting one of them in `.env` does nothing, download the newest [`docker-compose.yml`](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/docker-compose.yml) over yours (your `.env` stays as it is).
- **Download:** in `data/brushfall.config.json` (made by `brushfall init`, see [Command Line Tool](Command-Line-Tool)), using the **Config key** column. Restart the server after a change.
- **Studio Desk → Settings** changes the common ones without editing files (server name, welcome message, who can join, chat, players per realm, day length, hello notices and the check-in), and lists the rest. It saves them to `brushfall.config.json`.

Environment variables win over the config file, and an empty value means "not set". A setting set in `.env` shows a painted lock in Studio Desk and can't be changed there. To change it in Studio Desk instead, empty or delete its line in `.env` and run `docker compose up -d`.

On/off settings take `on`/`off`, `true`/`false`, `yes`/`no` or `1`/`0`. Anything else stops the server at start with a message naming the setting.

**Docker:** only the settings listed under `environment:` in `docker-compose.yml` reach the server. The ones marked below aren't in that list yet. Add a line for each one you want, like `PARENTS_HANG_CHILD_ART: ${PARENTS_HANG_CHILD_ART:-}`, or change it in Studio Desk where it can be.

The full, commented `.env` example is here: [.env.example](https://github.com/Twelve47Studios/brushfall_release/blob/main/.env.example).

## Your world

| Env var | Config key | Default | What it does |
|---|---|---|---|
| `SERVER_NAME` | `serverName` | `Brushfall` | Shown on the sign-in screen |
| `MOTD` | `motd` | a friendly welcome | Message of the day |
| `REGISTRATION` | `registration` | `approval` | Who can sign up: `approval`, `invite`, `open` or `closed`. See [Inviting Your Family](Inviting-Your-Family) |
| `INVITE_CODES` | `inviteCodes` | none | Older fixed invite codes that never run out. Comma list (env) or array (file). Prefer invite links |
| `ENABLED_REALMS` | `enabledRealms` | `pve,hardcore` | `pve` = Cozy Canvas (friendly), `hardcore` = Wet Paint (one life) |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | `admin` | | Creates this admin on start if the name is free, instead of the setup page at `/admin`. The example passwords from our guides and the most common ones are refused |
| `MAX_PLAYERS` | `maxPlayers` | `0` (unlimited; `init` and the example `.env` use `20`) | Players per realm, e.g. `20` or `pve:60,hardcore:30`. Extra players wait in a queue |
| `DAY_CYCLE_MINUTES` | `dayCycleMinutes` | `120` | Length of one day and night, in minutes. `0` = always daytime |
| `JOIN_NOTICES` | `joinNotices` | `all` | Who hears "Mia picked up a brush!" when a hero arrives: `all`, `family` or `off` |
| `CHECKINS` | `checkIns` | on | The tea-break check-in ("How's it going?" with three painted faces). `off` turns it off for everyone |

## Safety

| Env var | Config key | Default | What it does |
|---|---|---|---|
| `DEFAULT_CHAT_MODE` | `defaultChatMode` | `filtered` | Chat for accounts without their own setting: `full`, `filtered`, `presets`, `off` |
| `REGISTRATION_CAPTCHA` | `registrationCaptcha` | `auto` | Sign-up puzzle against bots: `auto` (on for internet servers with open or approval sign-ups), `on`, `off`; also a Studio Desk setting (live) |
| `PARENTS_HANG_CHILD_ART` | `parentsHangChildArt` | on | A linked parent may hang or send back their own child's paintings from the Family panel. `off`: only Framers and up review art (needs a restart) |
| `MAX_CONN_PER_IP` | `maxConnPerIp` | `20` | Connections allowed from one address |
| `BRUSHFALL_ADMIN_TOKEN` | | | Your own local admin key (16+ characters) instead of the generated `.admin-token` |

## Network and HTTPS

| Env var | Config key | Default | What it does |
|---|---|---|---|
| `PORT` | `port` | `8080` | Port the server listens on. With Docker, change `BRUSHFALL_PORT` instead |
| `HOST` | `host` | `0.0.0.0` | Which network address to listen on. `127.0.0.1` = only this computer (download only) |
| `BRUSHFALL_PORT` | | `8080` | Docker only: the port on your computer |
| `PUBLIC_URL` | `publicUrl` | | The address players use, e.g. `https://brushfall.yourfamily.com` |
| `TRUST_PROXY` | `trustProxy` | off | Turn on (`1`) behind Caddy, nginx, Cloudflare Tunnel or Tailscale |
| `TLS` | `tls` | | Built-in HTTPS: `self-signed` (see [HTTPS at home](Choosing-a-Setup#https-at-home)) |
| `TLS_CERT` / `TLS_KEY` | `tlsCert` / `tlsKey` | | Your own certificate files instead (with Docker, paths inside the container, e.g. under `/data/tls`) |
| `HTTP_PORT` | `httpPort` | | Optional extra port that redirects plain HTTP to HTTPS (only when built-in HTTPS is on) |
| `ALLOWED_ORIGINS` | `allowedOrigins` | | Extra web addresses allowed to connect (comma-separated). `PUBLIC_URL`, this computer and your home network are always allowed |
| `DATA_DIR` | | `./data` (`/data` in Docker) | Where your world lives (download: also `--data-dir`) |

**Docker add-ons** (see [Playing From Outside Home](Playing-From-Outside-Home)):

| Env var | What it does |
|---|---|
| `TUNNEL_TOKEN` | Cloudflare Tunnel token (`--profile tunnel`) |
| `TS_AUTHKEY`, `TS_HOSTNAME` | Tailscale auth key and machine name (`--profile tailscale`) |
| `TS_SERVE_FILE` | `tailscale-serve.json` (private) or `tailscale-funnel.json` (public) |
| `BRUSHFALL_DOMAIN` | Your domain for Caddy (`--profile https`) |
| `BRUSHFALL_TAG` | Image version: `latest`, `early` (every early build), or pin one like `0.2.0` |

## Backups

| Env var | Config key | Default | What it does |
|---|---|---|---|
| `BACKUP_INTERVAL_HOURS` | `backupIntervalHours` | `24` | Hours between automatic backups. `0` turns them off |
| `BACKUP_KEEP` | `backupKeep` | `7` | How many backups to keep (at least 1). See [Backups](Backups) |

## Report notifications

Reports always land in the Studio Desk's **Reports** tab. Optionally, get a ping too. Pick one, restart, then press **Send Test Ping** on the Reports tab.

| Env var | Config key | Default | What it does |
|---|---|---|---|
| `REPORT_WEBHOOK_URL` | `reportWebhookUrl` | | ntfy, Discord, Slack or JSON webhook for new reports |
| `REPORT_WEBHOOK_KIND` | `reportWebhookKind` | `auto` | `auto`, `discord`, `slack`, `ntfy` or `json` |
| `SMTP_URL` | `smtpUrl` | | `smtp(s)://user:password@host:port` for report emails |
| `REPORT_EMAIL_TO` / `REPORT_EMAIL_FROM` | `reportEmailTo` / `reportEmailFrom` | | Who report emails go to and come from |
| `PUBLIC_ISSUES_URL` | `publicIssuesUrl` | | Adds an "Open a public issue instead" button when forwarding a report. Use `https://github.com/Twelve47Studios/brushfall_release/issues/new` |

**Phone notifications with ntfy (easiest, free, no account):**

1. Install the **ntfy** app ([Android](https://play.google.com/store/apps/details?id=io.heckel.ntfy) / [iPhone](https://apps.apple.com/app/ntfy/id1625396347)).
2. Tap **+** and subscribe to a topic. Pick something hard to guess, because anyone who knows the topic name can read it, e.g. `brushfall-rivera-7k3q`.
3. Set `REPORT_WEBHOOK_URL=https://ntfy.sh/brushfall-rivera-7k3q`.

**Discord or Slack:** create an incoming webhook for a channel (Discord: *Channel settings → Integrations → Webhooks*; Slack: the *Incoming Webhooks* app) and paste its URL into `REPORT_WEBHOOK_URL`.

**Email (Gmail example):**

```sh
SMTP_URL=smtps://you%40gmail.com:abcdabcdabcdabcd@smtp.gmail.com:465
REPORT_EMAIL_TO=you@gmail.com
REPORT_EMAIL_FROM=you@gmail.com
```

Turn on 2-Step Verification in your Google account, create an **App password** at <https://myaccount.google.com/apppasswords>, and use those 16 letters as the password. Never use your normal Gmail password. Write the `@` in your address as `%40` inside `SMTP_URL`. Other providers work the same way with their SMTP host and port.

Notifications include the report's title and kind, and a link to it in the Studio Desk (set `PUBLIC_URL` so the link works from your phone). They never include screenshots.

## Updates and support links

| Env var | Config key | Default | What it does |
|---|---|---|---|
| `UPDATE_CHANNEL` | `updateChannel` | `stable` | `stable` (tested releases) or `early` (every change, may be rough). The choice in Studio Desk → Settings → Updates wins. See [Updating](Updating) |
| `UPDATE_FEED_URL` | `updateFeedUrl` | | Your own update feed (JSON) to check instead of the channel's. Leave empty |
| `DONATE_URL_PROJECT` | `donateUrlProject` | Brushfall's support page (GitHub Sponsors) | The "Support Brushfall" link |
| `DONATE_URL_HOST` | `donateUrlHost` | | Your own optional "help keep this server running" link |
| `MEASURE_BANDWIDTH` | `measureBandwidth` | off | Count bytes sent per realm for the Overview card (needs a restart) |

Realm Link settings are on the [Realm Link](Realm-Link#link-settings) page.

## For the `brushfall` tool

| Env var | What it does |
|---|---|
| `BRUSHFALL_ADMIN_PASSWORD` | Password for `brushfall admin create` when you don't type one (handy in scripts) |

Other variables you may spot in the code (`BUILD_ID`, `CLIENT_DIST`, `ART_DIR`, `TEST_WORLD`, `BRUSHFALL_DOCKER`, `BRUSHFALL_LAUNCHER` and friends) are set by the Docker image, the launcher or the test tools. Leave them alone.
