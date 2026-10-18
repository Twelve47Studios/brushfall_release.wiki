# FAQ

### What is Brushfall?

A cozy, comedic fantasy adventure you play in a web browser, with your family and friends, on a server you run at home. The world starts out unfinished, and the people who play in it paint it in. It's a personal project made by **Nicholas Schiavi**.

![The world of Brushfall](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/world.png)

### Does it cost anything?

No. Brushfall is free for personal, family and non-commercial hosting. There are no ads and nothing for sale in the game. Donations are welcome but never unlock anything. See [Supporting Brushfall](Supporting-Brushfall).

### Why do I have to host it myself?

So your family's world stays yours. There's no central Brushfall server: your accounts, chats and paintings live on your own computer, and nobody else can see them. It also means Brushfall keeps working as long as your computer does.

### Do I need to be technical?

No. If you can copy and paste a command, you can host it. Start with the [Quick Start](Quick-Start), or the page for your computer: [Windows](Windows), [macOS](macOS), [Linux](Linux), [Raspberry Pi](Raspberry-Pi).

### What devices can play?

Anything with a modern web browser: computers, tablets and phones, with mouse and keyboard, touch, or a game controller. Nothing to install, though phones and tablets can add it to their home screen like an app (needs [HTTPS](Choosing-a-Setup#https-at-home)).

### How many people can play?

A Raspberry Pi handles a family (up to about 20 online). A small cloud server handles about 50, and a bigger one with a few cores a few hundred. See [How big a computer do I need?](Choosing-a-Setup#how-big-a-computer-do-i-need)

### Is it safe for my kids?

It's made for them. Only people you approve can join, chat is filtered by default (or limited to friendly phrases, or off), and each child's grown-ups (as many as you like: mom, dad, grandparents) set play time, quiet hours and Safe Paths. Reports about other players stay on your server. See [Family and Kid Safety](Family-and-Kid-Safety).

### Does my server send anything to you?

No. The only thing it does on its own is ask "what's the newest version?": once an hour, or every 10 minutes if you follow early builds. That question sends nothing about your server. Reports reach the Brushfall project only if an admin chooses to forward one, after reviewing exactly what's included, through their own email or browser.

### Can grandparents in another house play?

Yes. See [Playing From Outside Home](Playing-From-Outside-Home). Cloudflare Tunnel and Tailscale both work without touching your router.

### Can two families share one world?

Yes, with [Realm Link](Realm-Link): both households run a copy, and if one computer is switched off, the other takes over.

### What's the "hardcore" realm?

Brushfall has two realms. **Cozy Canvas** is the classic adventure: fall over, get back up, try again. **Wet Paint** gives every hero one life; if they fall, they're framed forever in the Hall of Masterpieces. You can turn either off with `ENABLED_REALMS`.

### What's a Sprout hero?

A kid-friendly hero with a helpful autopilot, so even little ones can join in. When you make a Sprout, one more step asks who it's for: how well they read (**Not reading yet**, **Reading a little** or **Reads on their own**) and **How much help** (**Play for me**: the game plays and they press one big **Hit it!** button; **Play with me**: three moves of their own). A grown-up can change both later in Grown-up Settings or the Family panel. Sprouts play in the Cozy Canvas realm. An admin can switch any Cozy Canvas hero to or from a Sprout on the Studio Desk (**Players**, then the hero's **Make a Sprout** / **Make a Regular Hero** button), even while they're playing.

### Who is Dab? Can we turn him off?

Dab is a friendly flying helper who shows new players around with a few tips. Every new account is asked once whether they'd like him. Change it any time in **Settings › Play › Show me around**. Grown-ups can set it for a child in the Family panel.

### Can we change the art?

Yes, that's the whole idea! Anyone can paint in the in-game **Atelier** (little ones get a simpler **Little Atelier**). A grown-up with the admin or Framer role hangs the paintings they like from the [Studio Desk](Studio-Desk), and parents can hang their own child's paintings from the Family panel. Stand near a hung painting by you or someone in your party and the whole party gets a small boost. Your art is yours.

![The Atelier](https://raw.githubusercontent.com/Twelve47Studios/brushfall_release/main/assets/screenshots/atelier.png)

### Is the source code available?

No. Brushfall is closed-source: you get a ready-to-run server, not the source code. See [License in Plain Words](License-in-Plain-Words).

### It says "preview". Is it finished?

Not yet. Brushfall is in early access, so things will change and you may find bugs. Your world should carry over between versions; keep backups anyway. Want every change as soon as it's made? Pick **Early builds** in **Studio Desk › Settings › Updates** (newest first, sometimes a little rough). See [Updating](Updating). See [PREVIEW.md](https://github.com/Twelve47Studios/brushfall_release/blob/main/PREVIEW.md).

### How do I report a bug or suggest an idea?

[Open an issue](https://github.com/Twelve47Studios/brushfall_release/issues/new/choose), use **Report a Problem** in the game and forward it from your Studio Desk, or email **brushfallgame@gmail.com**. Security problems: please report privately, see [SECURITY.md](https://github.com/Twelve47Studios/brushfall_release/blob/main/SECURITY.md).
