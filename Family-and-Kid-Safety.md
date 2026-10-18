# Family and Kid Safety

Brushfall is made for families. Your server is your own little world: nobody gets in unless you let them, and the grown-ups decide how each child plays.

There are two places to set things up:

- **In the game, Settings → More → Family** (for every grown-up who looks after a child): your kids' chat, play time, Safe Paths, party invites, painting, and each Sprout hero's reading level and how much help it gets.
- **The Studio Desk** (for the host): who can join, the server's default chat, reports and moderation, and every family's settings on the **Families** tab. See [Studio Desk](Studio-Desk).

![The Family panel](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/family-panel.png)

## Grown-up controls in the Family panel

Sign in with your grown-up account and open **Settings → More → Family**. Make or link your kids' accounts there (see [Inviting Your Family](Inviting-Your-Family#accounts-for-kids)), then choose for each child:

### Grown-ups (more than one per child)

A child can have several grown-ups: mom, dad, a grandparent, a step-parent (up to 6). Each child's card lists all of them. Every grown-up has the same say: any of them can change any setting below, and the others see the change the next time they open the panel (a child who is playing gets it straight away).

- **Add a grown-up:** type their account name under **Grown-ups** and press **Ask**. They see "… asked you to help look after …" at the top of their own Family panel and press **Say Yes** (or **No Thanks**). It has to be a grown-up's account, not a child's.
- **Remove:** any of the child's grown-ups can take another one off, or **Cancel** an ask that's still waiting.
- **Unlink** on a child's card means *you* stop looking after them; their other grown-ups still do.
- **A child always keeps at least one grown-up.** The last one can't step away or be removed. To let a child's account go entirely (say, they're old enough for their own), the host makes it a grown-up account in the Studio Desk's **Families** tab.
- One grown-up can look after many children (up to 8), and each child can have different grown-ups, so step-families and grandparents who help with several grandchildren all fit.

### Chat

| Choice | What it means |
|---|---|
| **Open** | Normal chat, with the always-on filter |
| **Family filter** | A stricter filter (recommended) |
| **Quick phrases** | They can only send friendly ready-made phrases. Great for little ones |
| **Off** | No player chat at all |

If you don't choose, the child uses the server's default (`DEFAULT_CHAT_MODE`, normally Family filter). A World Helper or admin can set a stricter limit on any account; a child's grown-ups can make it stricter still, but never looser.

### Play time

- **Daily play time:** Off, 30, 60, 90 or 120 minutes, or **Custom** (in 15-minute steps).
- **Quiet hours:** a time window when they can't play, for example 20:00 until 07:00 (adjust in 30-minute steps). It follows your local time.
- **+15 Minutes Today:** a one-tap bonus for special days.

Kids get friendly heads-ups at 10, 5 and 1 minutes left ("Five more minutes! Find a safe spot to stop."). When time's up, the game says goodbye gently and saves everything. If they're in the middle of a fight, it waits a little for the fight to finish first.

### Sprout heroes: reading and how much help

A **Sprout** is a hero for a young child: it follows its grown-up, never has to start over, and gets big, simple buttons. When you make one, a last step asks who it's for. Each Sprout hero keeps its own two choices, and you can change them any time in the Family panel (under each child's Sprout heroes) or in Grown-up Settings on the hero itself.

**Reading:**

- **Not reading yet:** pictures and voices. The quest is a picture card with no words, there are no text pop-ups, people talk out loud, and the voices stay on even if the device's Voices switch is off.
- **Reading a little:** short words beside the pictures (one line on the quest card, what people say in the chat), and a tap on the words reads them out.
- **Reads on their own:** the usual quest list and messages, with all the Sprout help still on.

**How much help:**

- **Play for me:** the game plays for them, and they press a big **Hit it!** button.
- **Play with me:** they get three moves of their own and tap quests themselves.

A new Sprout starts on whatever you pick; Sprout heroes made before this update keep the help they had, and their reading level matches it (Play for me: Not reading yet; Play with me: Reading a little). It changes at once, even mid-game. The host can turn any hero into a Sprout (or back) from the Studio Desk: see [Studio Desk](Studio-Desk#making-a-hero-a-sprout).

### Safe Paths

**Safe Paths** keeps a child out of areas that are much too hard for their hero, unless you're with them.

- A soft "wet paint" edge stops them from wandering into a zone well above their level. If a family grown-up is nearby in their party, they can go together.
- If they defeat the same creature over and over (not for a quest), that kind of creature gets sleepy for them for a few minutes, nudging them back toward their quests.

### Party invites

- **Family only** (default): only family (every one of their grown-ups, brothers and sisters, and [linked families](#linked-families)), and people already in their party, can invite them. Nobody else can ask to join a party they're in either.

**Follow me!** With "Always follow me" on, a child follows straight away when one of their grown-ups taps Follow me! in a party. If two of their grown-ups are in the party, they follow the party leader (when the leader is one of their grown-ups), otherwise the grown-up who joined the party first; a Follow me! from the other one asks the child first.
- **Anyone on this server:** any hero can send an invite. They can always say no.

### Who can see where your child is

Everyone playing on your server can see where everyone else is on the map, children included, and can use **Show the way** to walk over to them. Your server is a family-and-friends space: nobody gets in unless the host approved or invited them. Heroes inside a dungeon or a little house only show which part of the world they're in. Party invites still follow the setting above.

### Linked families

Grandparents, aunts and uncles, cousins: link your family with another grown-up's in **Settings → More → Family → Linked families**. Type their account name and press **Link Families**; they say yes in their own Family panel. Then both households count as family for "family only" invites, you hear when each other arrives, and you're at the top of each other's Play Together list.

Linking doesn't share your controls: only your kids' own grown-ups change their settings or lift their Safe Paths (to share those, add the other grown-up to the child instead, above). Either grown-up can press **Unlink** at any time.

### Ask a grown-up before painting

When on, a child playing a **Sprout** hero needs a grown-up to open the paint tools. The grown-up answers a quick multiplication question (or types a word shown in capitals) to unlock them. Sprout heroes always need the same check for **Report a Problem**, **Grown-up Settings** and the Family panel.

### Paintings waiting

When your child sends a painting from the Atelier, it shows up here, for every one of their grown-ups. Press **Hang It** to put it in the world, or **Send Back** and pick a kind reason your child will hear. The first answer counts: if another grown-up (or a Framer) already answered, you're told so. A Framer can still review it in the Studio Desk too. Hosts can turn this off with `PARENTS_HANG_CHILD_ART=false`.

### More choices

- **Show me around:** whether Dab, the friendly helper, pops up with tips.
- **Sign my paintings:** when on, your child's hero name (never the account name) shows on their hung paintings. When off, it says "a mystery apprentice".
- **Other heroes can inspect their gear:** turn it off to keep their gear private. A child can turn it off, but only a grown-up can turn it back on.

### Playing together without asking

When your child and you are both playing on the same server and realm, they're put in your party by themselves, whoever signs in first: you lead, and their party frame shows up on your screen. Brothers and sisters all join the same party. If two of their grown-ups are playing, they join the one already playing with family, otherwise their first grown-up. If they're far away or inside a house, the party still forms and you can **Hop to** them. If they're playing a Sprout hero, you can also bring them to you with **Bring Here**: the little sprout button on their party frame pops them in beside you, even out of a fight or a house, without them having to say yes.

- **Playing with a friend?** They aren't pulled away. If everyone in their party is family, you join it; otherwise you get the usual invite card to go along.
- **You're in another party?** You get a card to let them in; nobody moves unless you say yes.
- **Party full?** Nobody moves, and you're told why.
- **Left the party on purpose** (or removed from it, or you said no to the card)? They're left alone until one of you next signs in or switches heroes.
- With **Always follow me** on and you right there, they start following you straight away.

### Always follow me when we're in a party

When on, your child starts following you right away when you tap **Follow me!** in a party. Moving on their own stops it.

## Grown-up Settings on your child's screen

Sitting next to your child? On a Sprout hero or a child's account, open **Settings → More → Grown-up Settings** (after the grown-up check). You can change the hero's reading level and **How much help**, Dab the helper, Voices, Kid-readable text, interface size and calm motion without logging out. On a child's account it also lists the safety settings you chose (chat, play time, Safe Paths, party invites, painting) so they can see them; you change those in your own Family panel.

## The host's safety settings

| Setting | What to choose |
|---|---|
| `REGISTRATION` | `approval` or `invite` (see [Inviting Your Family](Inviting-Your-Family)). Never `open` on the internet |
| `DEFAULT_CHAT_MODE` | `filtered` (default), or `presets` for a world of younger kids, or `off` |
| Player limit (**Studio Desk → Settings**) | A sensible cap so the world never gets crowded. Change it any time; it applies at once |
| `REGISTRATION_CAPTCHA` | Leave on `auto` so bots can't sign up |
| `JOIN_NOTICES` | Who hears "Mia picked up a brush!" when a hero arrives: `all` (default), `family` or `off` |
| `PARENTS_HANG_CHILD_ART` | `true` (default) lets a child's grown-ups hang their paintings; `false` leaves it to Framers |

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
