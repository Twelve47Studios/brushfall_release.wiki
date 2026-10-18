# Inviting Your Family

## The easiest way: an invite link

1. Open the Studio Desk (`/admin`) and go to **Invites**.
2. Choose how many people can use it (1, 5, 20 or unlimited) and when it expires (1 day, 1 week, 30 days or never). Add a note if you like ("Cousins").
3. Press **Make Invite**.
4. Press **Copy Link** and send it by message or email, or let people scan the QR code with their phone camera.

People who sign up with an invite link get straight in, without waiting for approval. You can **Cancel Invite** any time, and anyone who already joined keeps their account.

From a terminal:

```sh
brushfall invite create --uses 5 --days 7 --note "Cousins"
```

(`--uses 0` means unlimited.)

## Who can sign up: `REGISTRATION`

The easiest way is the Studio Desk: **Settings → Who can join**, then **Save Changes**. It takes effect right away. You can also set `REGISTRATION` in `.env` (Docker) or `"registration"` in `brushfall.config.json` (download), then restart. A value set in `.env` wins, and the Studio Desk shows it with a lock.

| Mode | What happens | Good for |
|---|---|---|
| `approval` (default, for every new server) | Anyone with the address can ask to join. They wait in **Approvals** until a World Helper or admin says yes | Families |
| `invite` | Only people with an invite link can sign up | Friends and communities |
| `open` | Anyone can sign up straight away | A private home network only (refused once `PUBLIC_URL` is a public address) |
| `closed` | Nobody new | When everyone's already in |

**Approvals:** when someone asks to join, the Studio Desk's **Approvals** tab ("Who's knocking?") shows a badge, and so does the **Studio** button in the game for World Helpers and admins (its **New Players** tab). Only approve people you know. If you don't recognize a sign-up, press **Turn Away**.

*(Older setups: fixed codes in `INVITE_CODES` still work, but they never expire, so prefer invite links.)*

## Accounts for kids

Grown-ups can make accounts for their kids, or link accounts the kids already have, right in the game:

1. Sign in to the game with **your** (grown-up) account.
2. Open **Settings → More → Family**.
3. Press **Make a Child Account** (choose a painter name, password and chat, then **Make Account**) or **Link Existing Account** (you'll need that account's password, so nobody can link an account that isn't theirs, then **Link Account**).

On an `approval` server, a new child account waits for a World Helper or admin to approve it, like any sign-up (it shows "Waiting for approval" in your Family panel, and "Family account made by" your name in Approvals). Accounts made by a World Helper or admin are ready straight away. When sign-ups are `closed`, nobody can make new child accounts.

Then set chat, play time, Safe Paths and more for each child. See [Family and Kid Safety](Family-and-Kid-Safety).

**More than one grown-up?** Mom, dad and grandparents can all look after the same child. Once the child's account is made, open their card in the Family panel, type the other grown-up's account name under **Grown-ups** and press **Ask**; they press **Say Yes** in their own Family panel. (A child who already has a grown-up can't be linked again with their password: ask their grown-up to add you.) See [Family and Kid Safety](Family-and-Kid-Safety#grown-ups-more-than-one-per-child).

![The Family panel](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/family-panel.png)

Admins can also link a grown-up and a kid from the Studio Desk's **Families** tab: type both account names and press **Link** (no ask needed; do it again with another grown-up to give a child several).

**Playing at the same time?** A linked child joins their grown-up's party by themselves when you're both playing on the same server and realm, whoever signs in first. See [Family and Kid Safety](Family-and-Kid-Safety#playing-together-without-asking).

## Two households, one adventure

Is your brother's family playing on the same server? Link your families (**Settings → More → Family → Linked families**, see [Family and Kid Safety](Family-and-Kid-Safety#linked-families)), so their kids' "family only" invites let you in too. Then open **Party (O)**, press **Join** next to them, and **Hop to** them once you're in. In a party you can see each other's quests: tap the scroll on someone's party frame (or **Help with Mia's quests** in their menu) and **Take me there** walks you to where they need a hand.

## Joining from tablets and phones

At home, open the Studio Desk's **Hosting** tab and scan its QR code with the device's camera. For relatives in other houses, see [Playing From Outside Home](Playing-From-Outside-Home).

![Brushfall on a phone](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/mobile.png)

**Tip:** encourage fun hero names instead of real names, schools or towns.
