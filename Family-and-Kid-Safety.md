# Family and Kid Safety

Brushfall is made for families. Your server is your own little world: nobody gets in unless you let them, and the grown-ups decide how each child plays.

There are two places to set things up:

- **In the game, Settings → More → Family** (for every parent): your kids' chat, play time, Safe Paths, party invites, painting and how much help their Sprout heroes get.
- **The Studio Desk** (for the host): who can join, the server's default chat, reports and moderation, and every family's settings on the **Families** tab. See [Studio Desk](Studio-Desk).

![The Family panel](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/family-panel.png)

## Parent controls in the Family panel

Sign in with your grown-up account and open **Settings → More → Family**. Make or link your kids' accounts there (see [Inviting Your Family](Inviting-Your-Family#accounts-for-kids)), then choose for each child:

### Chat

| Choice | What it means |
|---|---|
| **Open** | Normal chat, with the always-on filter |
| **Family filter** | A stricter filter (recommended) |
| **Quick phrases** | They can only send friendly ready-made phrases. Great for little ones |
| **Off** | No player chat at all |

If you don't choose, the child uses the server's default (`DEFAULT_CHAT_MODE`, normally Family filter). A World Helper or admin can set a stricter limit on any account; parents can make it stricter still, but never looser.

### Play time

- **Daily play time:** Off, 30, 60, 90 or 120 minutes, or **Custom** (in 15-minute steps).
- **Quiet hours:** a time window when they can't play, for example 20:00 until 07:00 (adjust in 30-minute steps). It follows your local time.
- **+15 Minutes Today:** a one-tap bonus for special days.

Kids get friendly heads-ups at 10, 5 and 1 minutes left ("Five more minutes! Find a safe spot to stop."). When time's up, the game says goodbye gently and saves everything. If they're in the middle of a fight, it waits a little for the fight to finish first.

### How much help for Sprout heroes

A **Sprout** is a hero for a young child: it follows its grown-up, never has to start over, and gets big, simple buttons. Pick one of two picture cards for each child:

- **Can't read yet:** the game plays for them, and they press a big **Hit it!** button.
- **Reads a little:** they get three moves of their own and tap quests themselves.

It changes at once, even mid-game. The host can turn any hero into a Sprout (or back) from the Studio Desk: see [Studio Desk](Studio-Desk#making-a-hero-a-sprout).

### Safe Paths

**Safe Paths** keeps a child out of areas that are much too hard for their hero, unless you're with them.

- A soft "wet paint" edge stops them from wandering into a zone well above their level. If a family grown-up is nearby in their party, they can go together.
- If they defeat the same creature over and over (not for a quest), that kind of creature gets sleepy for them for a few minutes, nudging them back toward their quests.

### Party invites

- **Family only** (default): only family (including [linked families](#linked-families)), and people already in their party, can invite them. Nobody else can ask to join a party they're in either.
- **Anyone on this server:** any hero can send an invite. They can always say no.

### Linked families

Grandparents, aunts and uncles, cousins: link your family with another grown-up's in **Settings → More → Family → Linked families**. Type their account name and press **Link Families**; they say yes in their own Family panel. Then both households count as family for "family only" invites, you hear when each other arrives, and you're at the top of each other's Play Together list.

Linking doesn't share your controls: only you change your own kids' settings, and only you can lift their Safe Paths. Either grown-up can press **Unlink** at any time.

### Ask a grown-up before painting

When on, a child playing a **Sprout** hero needs a grown-up to open the paint tools. The grown-up answers a quick multiplication question (or types a word shown in capitals) to unlock them. Sprout heroes always need the same check for **Report a Problem**, **Grown-up Settings** and the Family panel.

### Paintings waiting

When your child sends a painting from the Atelier, it shows up here. Press **Hang It** to put it in the world, or **Send Back** and pick a kind reason your child will hear. A Framer can still review it in the Studio Desk too. Hosts can turn this off with `PARENTS_HANG_CHILD_ART=false`.

### More choices

- **Show me around:** whether Dab, the friendly helper, pops up with tips.
- **Sign my paintings:** when on, your child's hero name (never the account name) shows on their hung paintings. When off, it says "a mystery apprentice".
- **Other heroes can inspect their gear:** turn it off to keep their gear private. A child can turn it off, but only a grown-up can turn it back on.

### Always follow me when we're in a party

When on, your child starts following you right away when you tap **Follow me!** in a party. Moving on their own stops it.

## Grown-up Settings on your child's screen

Sitting next to your child? On a Sprout hero or a child's account, open **Settings → More → Grown-up Settings** (after the grown-up check). You can change **How much help**, Dab the helper, Voices, Kid-readable text, interface size and calm motion without logging out. On a child's account it also lists the safety settings you chose (chat, play time, Safe Paths, party invites, painting) so they can see them; you change those in your own Family panel.

## The host's safety settings

| Setting | What to choose |
|---|---|
| `REGISTRATION` | `approval` or `invite` (see [Inviting Your Family](Inviting-Your-Family)). Never `open` on the internet |
| `DEFAULT_CHAT_MODE` | `filtered` (default), or `presets` for a world of younger kids, or `off` |
| `MAX_PLAYERS` | A sensible cap so the world never gets crowded |
| `REGISTRATION_CAPTCHA` | Leave on `auto` so bots can't sign up |
| `JOIN_NOTICES` | Who hears "Mia picked up a brush!" when a hero arrives: `all` (default), `family` or `off` |
| `PARENTS_HANG_CHILD_ART` | `true` (default) lets parents hang their own child's paintings; `false` leaves it to Framers |

More in [All Settings](All-Settings).

## Reports and moderation

Kids can tap **Report a Problem** in the game: something broke, art looks wrong, an idea, or **someone was unkind**.

- **Every report stays on your server.** You'll find them in the Studio Desk under **Reports**.
- "Someone was unkind" reports are visible to admins and World Helpers only (never Framers), and they can **never** be forwarded to the Brushfall project.
- Act calmly: mute or give a time out first, then talk to the families involved. A World Helper or admin can also set a stricter chat limit for an account (Studio Desk → **Players**). Everything moderators do is recorded in the **Log**.

## Good habits for hosts

- **Know who's in.** Approve only people you know.
- **No personal details in names.** Encourage fun hero names instead of real names, schools or towns.
- **Keep the admin account grown-up only,** with 2-step sign-in on.
- **Give a trusted grown-up the World Helper role** so you're not the only one who can help.
- **Talk about it.** Tell your kids what to do if someone is unkind: tap **Report a Problem** and tell a grown-up. They're never in trouble for reporting.
- **Dinner time?** Use the Studio Desk's **Message** tab ("Dinner in 10 minutes!") to tell everyone at once.

## Privacy

Your world lives in one folder on your own computer. Your server never sends accounts, chats, paintings, reports or statistics to the Brushfall project. The only thing it asks the internet on its own is "what's the newest version?" (see [Updating](Updating)).
