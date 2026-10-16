# Playing From Outside Home

At home, everyone joins with your computer's address. For grandparents, cousins and friends in other houses, pick **one** of these:

| | Cloudflare Tunnel | Tailscale | Caddy (always-on) |
|---|---|---|---|
| Address | `https://brushfall.yourfamily.com` | `https://brushfall.<your-tailnet>.ts.net` | `https://play.yourfamily.com` |
| Needs a domain | Yes (about $10 a year) | No | Yes |
| Router changes | None | None | Ports 80 and 443 open |
| Who can reach it | Anyone with the link | Only invited devices (or anyone, with Funnel) | Anyone with the link |
| Best for | Family and friends, computer at home | The most private option | A cloud server, bigger groups |

These steps use Docker. All three need the `.env` and `docker-compose.yml` from the [Quick Start](Quick-Start).

## The easiest way: the setup script with Tailscale Funnel

No domain, no router changes, and a real `https://` address anyone with the link can open. Free for families.

1. Make a free account at <https://tailscale.com>.
2. In the Tailscale admin console:
   - **DNS**: turn on **MagicDNS** and **HTTPS Certificates**.
   - **Access controls**: allow Funnel (Tailscale's guide: <https://tailscale.com/kb/1223/funnel>).
   - **Settings → Keys** (<https://login.tailscale.com/admin/settings/keys>): **Generate auth key**. Copy it.
3. Run the setup script from the [Quick Start](Quick-Start) with `--share` (Windows: `-Share`):
   ```sh
   sh setup.sh --share
   ```
   ```powershell
   powershell -ExecutionPolicy Bypass -File setup.ps1 -Share
   ```
   Already set up? That's fine: it keeps your world and settings. (Run without `--share`, the script also asks at the end whether you want this.)
4. Paste the auth key when it asks. It stays hidden while you type, and it's saved only in your `.env` (which only your account can read).

The script starts Tailscale, finds your world's new address, puts it in `.env` as `PUBLIC_URL`, restarts Brushfall and prints the address, for example `https://brushfall.tail1234.ts.net`. That's the link to send to family. The very first visit can take a minute while Tailscale makes the certificate. Keep sign-ups on `approval` or `invite`.

From then on, `docker compose up -d` and updates include Tailscale by themselves (the script sets `COMPOSE_PROFILES=tailscale` in `.env`).

## Cloudflare Tunnel

A normal web address, no router changes.

1. Make a free account at <https://dash.cloudflare.com> and add your domain (you can buy one through Cloudflare).
2. Go to **Zero Trust → Networks → Tunnels → Create a tunnel**. Choose **Cloudflared**, give it a name, and on the install screen choose **Docker**. Copy the long **token** from the command it shows (the part after `--token`).
3. Add a **public hostname**: for example subdomain `brushfall`, your domain, service type **HTTP**, URL **`brushfall:8080`**.
4. In `.env`, set:
   ```sh
   TUNNEL_TOKEN=paste-the-token-here
   PUBLIC_URL=https://brushfall.yourfamily.com
   TRUST_PROXY=1
   ```
5. Start it with the tunnel add-on:
   ```sh
   docker compose --profile tunnel up -d
   ```

Open `https://brushfall.yourfamily.com`. That's the link to send to family.

*Just trying it out?* Install `cloudflared` and run `cloudflared tunnel --url http://localhost:8080`. It prints a temporary `https://….trycloudflare.com` address with no account at all. The address changes every time, so it's good for a test, not for family.

## Tailscale

No domain needed, and private by default. (Want it public with Funnel? [The setup script](#the-easiest-way-the-setup-script-with-tailscale-funnel) does all of this for you.)

1. Make a free account at <https://tailscale.com>.
2. In the Tailscale admin console:
   - **Settings → Keys → Generate auth key**. Copy it.
   - **DNS**: turn on **MagicDNS** and **HTTPS Certificates**.
3. Get the Tailscale settings file (in your `brushfall` folder):
   ```sh
   mkdir -p deploy
   curl -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/deploy/tailscale-serve.json -o deploy/tailscale-serve.json
   curl -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/deploy/tailscale-funnel.json -o deploy/tailscale-funnel.json
   ```
   (Windows PowerShell: use `curl.exe` instead of `curl`.)
4. In `.env`, set:
   ```sh
   TS_AUTHKEY=paste-the-key-here
   TRUST_PROXY=1
   ```
5. Start it with the Tailscale add-on:
   ```sh
   docker compose --profile tailscale up -d
   ```
6. Your world is at `https://brushfall.<your-tailnet>.ts.net` (the Tailscale admin console shows the full name). Put that address in `.env` as `PUBLIC_URL=...` and run the command from step 5 again.

**Private (the default):** only devices in your Tailscale network can reach it. Each relative installs the Tailscale app and accepts your invite (admin console → **Users → Invite users**, or share just this machine). This is the most private option.

**Public with Funnel:** set `TS_SERVE_FILE=tailscale-funnel.json` in `.env`, allow Funnel in your Tailscale access policy, and run step 5 again. Then anyone with the link can reach it over HTTPS, still with no domain. Keep sign-ups on `approval` or `invite`.

## Always-on with Caddy (HTTPS)

For a small cloud server (any provider's ~$5/month Linux server) or a home server with ports open. Caddy gets and renews a free HTTPS certificate by itself.

1. Install Docker on the server (see [Linux](Linux#1-install-docker)) and do the [Quick Start](Quick-Start) there.
2. Point your domain at the server: in your domain's DNS settings, add an **A record** for `play` (or whatever you like) with the server's public IP address.
3. Open ports **80** and **443** in the provider's firewall (at home: forward them on your router to this computer).
4. Get the Caddy settings file (in your `brushfall` folder):
   ```sh
   mkdir -p deploy
   curl -fsSL https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/deploy/Caddyfile -o deploy/Caddyfile
   ```
5. In `.env`, set:
   ```sh
   BRUSHFALL_DOMAIN=play.yourfamily.com
   PUBLIC_URL=https://play.yourfamily.com
   TRUST_PROXY=1
   ```
6. Start it with the HTTPS add-on:
   ```sh
   docker compose --profile https up -d
   ```

For a bigger community, also change these in `.env` (then run step 6 again):

```sh
REGISTRATION=invite
REGISTRATION_CAPTCHA=on
```

and set a player limit (say 150) in **Studio Desk → Settings**; it applies at once and you can change it any time.

(With a download, `./brushfall init --profile community --server-name "Your Server Name" --force` writes the same community settings. `--force` replaces your whole `brushfall.config.json`, so redo any other changes you made there.) Add **World Helpers**, and go through the checklist below.

## Keeping an internet server safe

Once your world is reachable from the internet, run through this list. The Studio Desk's **Hosting** tab and `brushfall doctor` check most of it for you.

- **HTTPS always:** use a tunnel, Tailscale or Caddy. Never send people to a plain `http://` address on the internet.
- **Limit sign-ups:** `approval` or `invite`, never `open`. Keep the sign-up puzzle on (Studio Desk → **Settings** → Sign-up puzzle, or `REGISTRATION_CAPTCHA`). Its Automatic choice skips invite-only servers, so if you post an invite link publicly, pick **Always on**.
- **2-step sign-in for every admin and World Helper:** required once your `PUBLIC_URL` is a public address, for everything but hanging paintings. The Studio Desk shows a **Set Up 2-Step Sign-In** button at the top until you do (it takes a minute with an authenticator app). Open sign-ups are refused on a public server: use approval or invite links.
- **World Helpers:** give a trusted grown-up the World Helper role (Players → **Make World Helper**). They can approve sign-ups, mute, kick, give time outs and read reports about players; everything they do appears in the **Log**.
- **Chat:** keep `DEFAULT_CHAT_MODE=filtered` (or `presets` for younger kids). Families can tighten chat per child.
- **Room limits:** set a player limit in **Studio Desk → Settings** so your computer and upload never get overwhelmed. You can change it any time, live.
- **Backups:** they're automatic; copy them off the machine now and then.
- **Updates:** the Studio Desk shows when a new version is ready. Updates often include safety fixes.
- **The local admin key:** when the server starts it writes `.admin-token` in your data folder. Some `brushfall` commands use it, and it only works from the same computer. Treat that file, like the whole data folder and your backups, as private as the world itself.
- **Forgotten passwords:** an admin can reset them (Players → tap a player → **Reset Password**).

## After you set a public address

- Set `PUBLIC_URL`, so invite links, QR codes and report notifications use the right address.
- Phones and tablets can now install Brushfall as an app from the browser's menu (**Add to Home Screen**).
