# Realm Link: two households, one world

Two households can run **the same world** on their own computers. Only one server runs the game at a time ("running the realm"); the other stands by with a full, constantly updated copy. If the running one is switched off, crashes or loses power, the other takes over, and players reconnect with the same login and heroes, usually within a few seconds.

Great for: grandparents and cousins who want the world to keep going when one family's computer is off.

> **Before you link:** a linked server can change anything on yours, including accounts and admins. Only link with households whose grown-ups you'd trust with your own server.

## Setting it up (about 10 minutes)

### 1. Both households run Brushfall

Both run the **same version**, with the [Quick Start](Quick-Start) (or a download).

### 2. Give players one address that works whichever server is up

The easiest way is Cloudflare Tunnel, with a connector at each house (see [Playing From Outside Home](Playing-From-Outside-Home#cloudflare-tunnel) for the basics):

- Make a **play** tunnel with the public hostname `play.yourfamily.com` → `http://brushfall:8080`. **Both houses use the same token** (`PLAY_TUNNEL_TOKEN`). Cloudflare sends players to whichever house is up.
- Make a separate **link** tunnel for each house (`a.link.yourfamily.com`, `b.link.yourfamily.com`, also → `http://brushfall:8080`), each with **its own** token (`LINK_TUNNEL_TOKEN`). The servers use these to talk to each other.
- At both houses, use the Realm Link compose file instead of the normal one:
  ```sh
  curl -fsSLO https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/docker-compose.link.yml
  ```
  In each house's `.env`, set the **same** `PUBLIC_URL` (`https://play.yourfamily.com`), that house's **own** `LINK_URL` (e.g. `https://a.link.yourfamily.com`), and the two tokens. Give the always-on house the higher `LINK_PRIORITY` (e.g. `200` there and `100` at the other).
- Start it at each house:
  ```sh
  docker compose -f docker-compose.link.yml up -d
  ```

*Tailscale instead?* Put both computers on the same tailnet and use their Tailscale addresses as `LINK_URL` (for example `http://100.101.102.103:8080`). Private addresses are allowed over plain http.

### 3. Pair them

1. On the first server's Studio Desk, open **Link → Make a Pairing Code**. Check the address shown is one the other house can reach.
2. On the second server: **Link → I Have a Code**. Enter the first server's address and the code. The code works once and expires after 10 minutes.

From a terminal instead: `brushfall link pair` on the first, then on the second:

```sh
brushfall link pair --code ABCDE-12345 --url https://a.link.yourfamily.com --self https://b.link.yourfamily.com
```

### 4. Watch them sync

The second server's players and heroes are merged into the shared realm. Watch it happen on the **Link** tab.

## Day to day

- **Link tab:** who's running the realm, each server's health, and whether they're in sync ("in sync" or "N changes behind").
- **Hand off** before switching a computer off: press **Hand Off to …** on the Link tab (or `brushfall link handoff`). Players move in about 2 seconds with nothing lost. Stopping the running server normally (`docker compose down`, or Ctrl+C in the `start.cmd` / Terminal window) also hands off automatically.
- **Heroes to check:** if the two servers were cut off from each other and the same hero was played on both, the newer version is kept. The other one appears under **Heroes to check**, where you can **Restore This Version** or **Dismiss** it. A hero who fell in the hardcore realm can't be restored.
- **Take Over Anyway** only appears if the running server vanished and this one may be missing recent progress. Use it only if the other server is gone for a long time.
- **Leave Link** (danger zone) unlinks a server. It keeps a copy of everything and runs on its own. To drop one household from a group, every server leaves and the ones staying pair again.
- **From a terminal:** `brushfall link status` shows the same as the Link tab, and `brushfall link handoff`, `brushfall link takeover --force` and `brushfall link leave --yes` do the same as the buttons.

## Updating linked servers

Update the server that's **standing by first**, then the one running the realm. While the versions differ, the link pauses with a warning on the Link tab ("Update so both run the same Brushfall version") and resumes by itself once both match.

## Link settings

Pairing in the Studio Desk sets everything up, so most families never touch these. They go in `.env`, or in `brushfall.config.json` under `"link": { ... }`.

| Env var | Config key (`link.`) | Default | What it does |
|---|---|---|---|
| `LINK_URL` | `url` | `PUBLIC_URL` | The address **other servers** use to reach this one |
| `LINK_PRIORITY` | `priority` | `100` | Higher runs the realm when both are up |
| `LINK_PEERS` | `peers` | from pairing | Other servers' addresses, comma-separated (instead of pairing) |
| `LINK_SECRET` | `secret` | from pairing | Shared secret, 32+ characters, the same on every server (instead of pairing) |
| `LINK_NODE_ID` | `nodeId` | random, remembered | This server's id |
| `LINK_LEASE_MS` | `leaseMs` | `12000` | How long before a standby takes over from a silent leader |
| `LINK_ALLOW_INSECURE` | `allowInsecure` | off | Allow plain-http addresses that aren't private (not recommended) |

**Backups of a linked server contain the link secret**, so keep them as private as the server itself.
