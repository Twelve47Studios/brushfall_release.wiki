# Troubleshooting

> **Where do I type these commands?** It depends on your setup (Docker, a download, or a Linux service). See [Command Line Tool](Command-Line-Tool).

## Start with the doctor

`brushfall doctor` checks your Node version, your settings file, data folder permissions, disk space and the port. If your world is open to the internet, it also checks HTTPS and sign-ups. It tells you what to fix.

- **Docker:** `docker compose exec brushfall brushfall doctor`
- **Download:** `./brushfall doctor` (Windows: `brushfall doctor`; the `brushfall-server` download: `node brushfall.mjs doctor`)

`brushfall status` shows whether the server is running, the version, how many accounts and heroes you have, your admins, the latest backup and whether an update is ready.

## Common problems

| Problem | Try this |
|---|---|
| "port is already allocated", "address already in use", or the doctor says "port 8080 is used by another program" | Something else is using it. Set `BRUSHFALL_PORT=8090` (Docker) or `PORT=8090` (download), restart, then use that port in the address |
| `docker: command not found` or "Cannot connect to the Docker daemon" | Docker isn't installed or isn't running. Start Docker Desktop (Windows, macOS) and wait for the whale icon to settle. On Linux: `sudo systemctl start docker` |
| "permission denied" when running `docker` on Linux | Run `sudo usermod -aG docker $USER`, then log out and back in |
| "Brushfall couldn't run Node.js (…/runtime/node)" | That download is for another kind of computer (for example the Intel Mac file on an Apple-chip Mac, or `linux-x64` on a Raspberry Pi). Download the file for yours (see [Choosing a Setup](Choosing-a-Setup#docker-or-a-download)) |
| "Brushfall couldn't run Node.js (node)" / `node` isn't recognized | That's the `brushfall-server` download, which needs Node.js 24: download the file for your computer instead (it has Node.js inside), or install Node.js 24 from <https://nodejs.org> and open a **new** terminal |
| Mac: "start.command" Not Opened / can't be opened | Once only: **Done**, then **System Settings → Privacy & Security → Open Anyway** (see [macOS](macOS)) |
| Windows: "Windows protected your PC" | Once only: **More info → Run anyway** (see [Windows](Windows)) |
| `./start.sh: Permission denied` | Run `sh start.sh` instead (or `chmod +x start.sh` once) |
| Phone says "Your connection is not private" | Expected with `TLS=self-signed`: tap **Advanced → Proceed** once per device |
| Other devices can't connect | Use the computer's address rather than `localhost` (the Studio Desk's **Hosting** tab shows it), allow Node/Docker through the firewall, and make sure both devices are on the same Wi-Fi (not a guest network) |
| A relative can't sign up | Check **Approvals** in the Studio Desk, or send them an invite link (**Invites**) |
| Forgot the admin password | Make a new admin with `brushfall admin create NewName`, sign in, then manage the old account in **Players** |
| Locked out by 2-step sign-in | Another admin can turn it off (Players → your name → **Turn Off 2-Step Sign-In**), or make a new admin with `brushfall admin create` |
| A kid's hero is stuck somewhere | `brushfall unstuck HeroName` sends them back to the nearest Easel |
| "Data folder is not writable" | Download: run as the user that owns the folder. Docker: the volume must be writable by user id 1000 |
| "Couldn't check for updates" | Harmless: your world runs fine offline. It usually means the computer can't reach the internet, or (with "no release has been published to the update feed yet") there's nothing to compare with yet |
| Something broke after an update | **Studio Desk › Settings › Updates › Go back** to the version you had before. If the world itself looks wrong, restore the backup made just before the update (see [Backups](Backups)). Then [tell us](https://github.com/Twelve47Studios/brushfall_release/issues/new/choose) |
| Tunnel or Tailscale address doesn't work | Check `TUNNEL_TOKEN` / `TS_AUTHKEY` in `.env`, that you started with the right `--profile`, and look at `docker compose logs cloudflared` or `docker compose logs tailscale` |
| The server stopped or restarted by itself | Look at the log (below) with "Errors and crashes": the server writes the whole error there before it stops. `brushfall doctor` also says when it last crashed |
| Caddy can't get a certificate | Your domain must point at this machine, and ports 80 and 443 must be open to the internet. See `docker compose logs caddy` |

## See what the server is saying

Your server keeps its own log in the `logs` folder inside your data folder (Docker: inside the `brushfall-data` volume). It's kept for a while, even after a crash or a restart.

- **Studio Desk:** **Server › Server Log** shows the newest lines, with "Errors and crashes" to see only the bad news, a search box, and **Download Logs** to save it all as one file. A report also has **Server log around this time**.
- **Command line:** `brushfall logs` (works with the server stopped). `--level error` for errors and crashes only, `--follow` to keep watching. From another computer: `brushfall logs --server https://your.address --user YourAdminName`
- **Docker:** `docker compose logs -f brushfall` (Ctrl+C to stop watching)
- **Download:** the messages are in the `start.cmd` / Terminal window
- **systemd:** `journalctl -u brushfall -f`

## Still stuck?

- Ask in the issue tracker with the **Help with hosting** form: <https://github.com/Twelve47Studios/brushfall_release/issues/new/choose>
- Or email **brushfallgame@gmail.com** with the output of `brushfall doctor` and `brushfall status`.

Please leave out passwords, invite links, tokens and keys.
