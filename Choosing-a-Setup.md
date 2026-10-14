# Choosing a Setup

Answer one question: **who's playing, and where are they?**

```
Everyone plays in our house, on our Wi-Fi?
 └─ yes → "Just our house"              (nothing to set up beyond the Quick Start)
 └─ no  → Family and friends elsewhere, but a handful of people, and this computer is often on?
           └─ yes → "Family and friends from home"   (Cloudflare Tunnel or Tailscale, no router changes)
           └─ no  → Lots of people, or it must always be on?
                     └─ "Bigger community / always-on"  (a small cloud server + your own domain + Caddy)
```

## Docker or a download?

| | Docker (recommended) | Download |
|---|---|---|
| You install | Docker Desktop (Windows, macOS) or Docker (Linux, Pi) | Nothing: the file for your computer has Node.js inside |
| Start it | paste one line: the [setup script](Quick-Start) (after that, `docker compose up -d`) | double-click `start.cmd` (Windows) or `start.command` (Mac), or run `./start.sh` (Linux, Pi) |
| Starts with the computer | Yes, by itself | You set that up (a [systemd service](Linux#run-it-as-a-service-download) on Linux) |
| Update | **Update now** in the Studio Desk, or `docker compose pull` then `docker compose up -d` | **Update now** in the Studio Desk, or `brushfall update` (see [Updating](Updating)) |
| HTTPS, tunnels, Tailscale | Built-in add-ons | Built-in self-signed HTTPS; tunnels you run yourself |

Both run exactly the same Brushfall. Pick Docker unless you can't install it, or want the fewest steps on one computer: then take the download. Downloads are on the [Releases page](https://github.com/Twelve47Studios/brushfall_release/releases), one file per kind of computer: `brushfall-<version>-windows-x64.zip`, `-macos-arm64.zip` (Mac with an Apple chip), `-macos-x64.zip` (Intel Mac), `-linux-x64.tar.gz` or `-linux-arm64.tar.gz` (Raspberry Pi 4/5). The first start asks you to allow it once (see your computer's page). Brushfall is in early access, so every release there is a preview.

## Just our house

1. Do the [Quick Start](Quick-Start), or the download steps on the [Windows](Windows), [macOS](macOS) or [Linux](Linux) page.
2. Open the Studio Desk, then the **Hosting** tab. Each device scans the QR code to join. (`brushfall start` shows the same code in the terminal.)
3. **Turn on HTTPS, even at home.** See [HTTPS at home](#https-at-home) below.
4. The family defaults are right for home: sign-ups need your approval, chat is filtered, room for 20 players.

### HTTPS at home

Browsers only allow some features on secure (`https://`) pages: installing Brushfall as an app on a phone or tablet, game controllers on some devices, and full screen on others.

1. **Docker:** open `.env` and set:
   ```sh
   TLS=self-signed
   ```
   **Download:** open `data/brushfall.config.json` (made by `brushfall init`, see your computer's page) and add this line just after the first `{`:
   ```json
   "tls": "self-signed",
   ```
2. Restart: `docker compose up -d` (Docker), or close the server window and start `start.cmd` / `start.command` / `./start.sh` again (download).
3. Open `https://<this computer's address>:8080` on each device. It shows a scary-looking "not private" warning **once**. Tap **Advanced → Continue / Proceed**, and you're done.

That warning is safe to accept here: the certificate came from your own computer.

## Family and friends from home

Your computer stays at home, but grandparents and cousins play from their houses. You don't need to touch your router. You have two good choices, **Cloudflare Tunnel** (a normal web address, needs a domain) or **Tailscale** (no domain, private by default). Both are explained step by step on [Playing From Outside Home](Playing-From-Outside-Home).

## Bigger community / always-on

For a larger group, or if your home computer sleeps, rent a small cloud server (any provider's ~$5/month Linux server), point a domain at it and let Caddy handle HTTPS. See [Playing From Outside Home → Always-on with Caddy](Playing-From-Outside-Home#always-on-with-caddy-https).

## How big a computer do I need?

The game server is light. In load tests one realm with **200 players** used about 6 ms of each 50 ms game tick, and **500 players** about 19 ms, well within budget on a single modern CPU core. Each connected player uses up to about **15 KB/s** (about 120 kbit/s) of upload bandwidth during a fight, less when things are calm.

| Players online | Computer | Memory | Home upload speed |
|---|---|---|---|
| up to 20 (a family) | Raspberry Pi 4/5, an old laptop, a NAS | 1 GB free | 3 Mbit/s |
| up to 50 | any recent PC or a $5 VPS (1 vCPU) | 1–2 GB | 8 Mbit/s |
| up to 150 | 2 vCPU VPS or a desktop | 2 GB | 20 Mbit/s |
| 300–500 | 2–4 vCPU dedicated cores | 4 GB | 60+ Mbit/s (use a VPS) |

`MAX_PLAYERS` caps each realm; extra players wait in a short queue. The Studio Desk's **Overview → How hard is the server working?** card shows live memory, tick times and connections.
