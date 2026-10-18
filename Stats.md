# Stats

Every hero has five main stats, plus a few extra ones that come from gear and talents. This page explains what each one does, with the real numbers the game uses.

You'll find your stats on the **Character** window (C). They come from five places, all added together:

- your **[calling](Callings)** (a starting amount, plus a bit more every level)
- your **[folk](Folk)** (a small bonus)
- your **gear**
- your **talents** (the Sketchbook)
- **buffs** you have right now (abilities, food, painted buffs)

## The five main stats

| Stat | In one line | Good for |
|---|---|---|
| **Might** | Hit harder up close | Easel Knights, Smudgeblades |
| **Finesse** | Hit harder from range, and land more critical hits | Charcoal Rangers, Smudgeblades |
| **Wit** | Stronger spells and more Ink | Splattermancers, Tinctors, Doodle Bards |
| **Grit** | More health, a little armor and healing over time | Everyone, Easel Knights most of all |
| **Heart** | Stronger healing and faster Ink refills | Tinctors, Doodle Bards |

### Might
Might is melee power. It raises **attack power**, which is how hard your weapon swings and physical abilities hit. How much it counts depends on your calling (see [Attack power and spell power](#attack-power-and-spell-power)).

### Finesse
Finesse is ranged power and precision.
- It raises **attack power** for Charcoal Rangers and Smudgeblades.
- Every point adds **0.12% critical hit chance**.
- For Splattermancers and Doodle Bards it also adds a little **spell power**.

### Wit
Wit is magic.
- It raises **spell power** for the spellcasting callings.
- Every point adds **2 max Ink**.
- Every point adds **0.04 Ink per second**.

### Grit
Grit is toughness.
- Every point adds **8 max health** (plus your calling's health bonus, so an Easel Knight gets about 11).
- Every point adds **0.5 armor**.
- Every point adds **0.05 health per second** while you're out of a fight.

### Heart
Heart is care for others.
- Every point adds **0.4 healing power**.
- Every point adds **1 max Ink**.
- Every point adds **0.12 Ink per second**, the biggest Ink refill of any stat.
- For Tinctors and Doodle Bards it also raises **spell power**.

## The extra stats (from gear and talents)

| Stat | What it does |
|---|---|
| **Armor** | Takes a bite out of hits you take. Full effect on weapon hits, about a third of the effect on paint (spells). |
| **Crit %** | Adds straight to your critical hit chance. A critical hit does **75% more** damage, and a critical heal heals **60% more**. |
| **Haste %** | Makes your weapon swing faster, your casts shorter and the short wait between abilities shorter. It does not shorten long cooldowns. |

## The numbers on your Character window

These are worked out from the stats above. "Level" is your hero's level.

| Number | How it's worked out |
|---|---|
| **Max health** | (40 + 14 per level + 8 per Grit), plus your calling's health bonus |
| **Max Ink** | 60 + 6 per level + 2 per Wit + 1 per Heart |
| **Attack power** | your calling's attack stats (below) + 2 per level |
| **Spell power** | nine tenths of your calling's spell stats (below) + 1.5 per level |
| **Healing power** | spell power + 0.4 per Heart |
| **Critical hit chance** | 5% + 0.12% per Finesse + Crit %, never more than 50% |
| **Armor** | your calling's starting armor + armor from gear + 0.5 per Grit |
| **Ink per second** | (2 + 0.12 per Heart + 0.04 per Wit), plus your calling's Ink refill bonus |
| **Health per second** | 1 + 0.4 per level + 0.05 per Grit (out of a fight only) |

**Out of a fight**, everyone also gets back **2% of max health and 2% of max Ink every second** on top of the numbers above, so you're ready again quickly.

**Talents** can add a percentage on top of some of these (for example "+5% max health"), and a few folk add their own (below).

### How armor works
Armor cuts a share of the damage from each hit:

> share blocked = armor ÷ (armor + 60 + 18 × the attacker's level)

So armor counts for less against higher-level foes, and it never blocks more than **75%** of a hit. Weapon hits feel the full share. Paint (spell) hits feel about a third of it.

### Creatures above and below your level
The level gap matters too.
- Against a creature **higher** than you, each level of difference takes **9%** off your damage (but you always do at least 35%), and you miss more often: **3%**, plus **5%** for each level it's above you (up to 60%).
- Against a creature **lower** than you, you miss just **3%** of the time, and you do **3%** more damage per level of difference (up to 15%).

## Attack power and spell power

Each calling counts different stats toward its power. A stat listed twice counts double.

| Calling | Attack power from | Spell power from | Health bonus | Starting armor | Ink refill bonus |
|---|---|---|---|---|---|
| **Easel Knight** | Might, Might, Grit | Wit | +35% | 40 | 10% less |
| **Tinctor** | Might | Wit, Heart, Heart | none | 10 | +30% |
| **Splattermancer** | Might | Wit, Wit, Finesse | 5% less | 8 | none |
| **Smudgeblade** | Might, Finesse, Finesse | Wit | +5% | 20 | none |
| **Charcoal Ranger** | Finesse, Finesse, Might | Wit | none | 18 | none |
| **Doodle Bard** | Might | Wit, Heart, Finesse | none | 12 | +15% |

## Where each calling starts, and what it gains every level

At level 1 a hero has the starting amount. Every level after that adds the "per level" amount (fractions add up and count once they make a whole point).

| Calling | Might | Finesse | Wit | Grit | Heart |
|---|---|---|---|---|---|
| **Easel Knight** | 8 (+1.6) | 4 (+0.5) | 2 | 9 (+2) | 3 (+0.4) |
| **Tinctor** | 3 | 3 | 7 (+1.2) | 6 (+1.1) | 9 (+1.8) |
| **Splattermancer** | 2 | 5 (+0.7) | 10 (+2) | 5 (+1) | 4 |
| **Smudgeblade** | 6 (+0.9) | 9 (+1.8) | 3 | 6 (+1.1) | 3 |
| **Charcoal Ranger** | 4 (+0.5) | 10 (+2) | 3 | 6 (+1) | 3 |
| **Doodle Bard** | 3 | 5 (+0.5) | 7 (+1.3) | 6 (+1.1) | 7 (+1.3) |

## Folk bonuses

| Folk | Stat bonus | Special |
|---|---|---|
| **Kettlekin** | +2 Grit, +1 Might | Boiling Point: +5% damage while below half health |
| **Lotlings** | +2 Heart, +1 Grit | Regrowth: 50% faster health regeneration out of a fight |
| **Crowcourt** | +2 Finesse, +1 Wit | Shiny Sense: slightly better odds of finding rare loot |
| **Shellbacks** | +2 Grit, +1 Heart | Home Sweet Shell: +10% armor |
| **Mothkin** | +2 Wit, +1 Heart | Dust Wings: +5% spell power |
| **Sporelings** | +1 Might, +1 Finesse, +1 Grit | We Are Many: +3% to all damage and healing |
| **Sketchlings** | +1 Wit, +1 Finesse, +1 Heart | Work in Progress: 5% more experience |

## What gear gives

Each kind of armor leans toward certain stats:

| Armor | Usually has |
|---|---|
| **Cloth** | Wit, Heart, Grit |
| **Leather** | Finesse, Might, Grit |
| **Plate** | Might, Grit, Heart |

Charms carry Crit % and Grit.

## A quick example

A level 10 Easel Knight with no gear (a Kettlekin):

- Grit: 9 + 2 × 9 levels = 27, +2 from Kettlekin = **29**
- Max health: 40 + 14 × 10 + 8 × 29 = 412, plus the Easel Knight's 35% health bonus = **556**
- Armor: 40 + 0.5 × 29 = 54.5, shown as **55**, which blocks about 19% of a level 10 creature's swing (55 ÷ (55 + 60 + 180))
