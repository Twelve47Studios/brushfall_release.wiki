# Inviting Your Family

## The easiest way: an invite link

1. Open the Studio Desk (`/admin`) and go to **Invites**.
2. Choose how many people can use it (1, 5, 20 or unlimited) and when it expires (1 day, 1 week, 30 days or never). Add a note if you like ("Cousins").
3. Press **Make Invite**.
4. Send the link by message or email, or let people scan the QR code with their phone camera.

People who sign up with an invite link get straight in, without waiting for approval. You can cancel an invite any time, and anyone who already joined keeps their account.

From a terminal:

```sh
brushfall invite create --uses 5 --days 7 --note "Cousins"
```

(`--uses 0` means unlimited.)

## Who can sign up: `REGISTRATION`

Set `REGISTRATION` in `.env` (Docker) or `"registration"` in `brushfall.config.json` (download), then restart.

| Mode | What happens | Good for |
|---|---|---|
| `approval` (default) | Anyone with the address can ask to join. They wait in **Approvals** until a World Helper or admin says yes | Families |
| `invite` | Only people with an invite link can sign up | Friends and communities |
| `open` | Anyone can sign up straight away | A private home network only |
| `closed` | Nobody new | When everyone's already in |

**Approvals:** when someone asks to join, the Studio Desk's **Approvals** tab ("Who's knocking?") shows a badge. Only approve people you know. If you don't recognise a sign-up, press **Turn Away**.

*(Older setups: fixed codes in `INVITE_CODES` still work, but they never expire, so prefer invite links.)*

## Accounts for kids

Grown-ups can make accounts for their kids, or link accounts the kids already have, right in the game:

1. Sign in to the game with **your** (grown-up) account.
2. Open **Settings → Family**.
3. Press **Make a Child Account** (choose a painter name, password and chat) or **Link Existing Account** (you'll need that account's password, so nobody can link an account that isn't theirs).

Then set chat, play time, Safe Paths and more for each child. See [Family and Kid Safety](Family-and-Kid-Safety).

![The Family panel](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/family-panel.png)

Admins can also link a grown-up and a kid from the Studio Desk's **Families** tab.

## Joining from tablets and phones

At home, open the Studio Desk's **Hosting** tab and scan its QR code with the device's camera. For relatives in other houses, see [Playing From Outside Home](Playing-From-Outside-Home).

![Brushfall on a phone](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/mobile.png)

**Tip:** encourage fun hero names instead of real names, schools or towns.
