# Updating

New versions are listed on the [Releases page](https://github.com/Twelve47Studios/brushfall_release/releases) with what's new. Brushfall is in early access, so read the release notes before updating (see [PREVIEW.md](https://github.com/Twelve47Studios/brushfall_release/blob/main/PREVIEW.md)).

## How you'll know

The Studio Desk tells you when an update is ready, and so does `brushfall status`. Your server checks about every 6 hours by asking the public Brushfall image on GitHub's container registry "what's the newest version?". That check sends nothing about your server. **What's new in Brushfall** on the Overview tab shows the release notes.

## Docker

In your `brushfall` folder:

```sh
docker compose pull
docker compose up -d
```

That's it. Players are reconnected automatically, and the game reloads itself at a safe moment. Your world (the `brushfall-data` volume) is kept.

**Stay on a specific version:** set `BRUSHFALL_TAG=0.2.0` in `.env` and run the two commands above. Set it back to `latest` to follow new releases again.

*Previews:* a version with a dash in it (like `0.3.0-beta.1`) is only used if you set `BRUSHFALL_TAG` to it. `latest` always means the newest regular release.

## Download

1. Back up first: `node brushfall.mjs backup`, and copy the backup somewhere safe.
2. Stop the server (close the `start.cmd` window, or Ctrl+C in Terminal).
3. Download the new `brushfall-server-<version>.zip` (or `.tar.gz`) from the [Releases page](https://github.com/Twelve47Studios/brushfall_release/releases).
4. Unpack it **over** your Brushfall folder, replacing the old files. **Keep your `data` folder**: it's your world, and the download doesn't contain one, so it's never overwritten.
5. Start the server again.

You can check a download against the release's `SHA256SUMS.txt`:

- **Windows (PowerShell):** `Get-FileHash brushfall-server-0.2.0.zip` and compare the long number with the one in `SHA256SUMS.txt`.
- **macOS:** `shasum -a 256 brushfall-server-0.2.0.zip`
- **Linux:** `sha256sum --check --ignore-missing SHA256SUMS.txt`

**About `brushfall update`:** on a download install, `node brushfall.mjs update` can do all of this for you (download, fingerprint check, backup, keeping the old version in `.previous/`) when your server has an update feed set in `UPDATE_FEED_URL`. Without a feed it tells you a new version exists and points you to the Releases page, so update by hand as above. `node brushfall.mjs update --check` just looks.

## If something goes wrong

Restore last night's backup (see [Backups](Backups)) and go back to the previous version: with Docker, set `BRUSHFALL_TAG` to the old version number. Then please [tell us what happened](https://github.com/Twelve47Studios/brushfall_release/issues/new/choose).

## Linked servers

Update the server that's **standing by** first, then the one running the realm. See [Realm Link](Realm-Link#updating-linked-servers).
