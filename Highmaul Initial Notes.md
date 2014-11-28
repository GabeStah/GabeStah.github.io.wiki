### Kargath Bladefist (2 tanks)

Kargath is a very basic introductory fight that only has a handful of mechanics to deal with and should be generally very simple.

***

[`Impale`](http://www.wowhead.com/spell=159113) is cast on the current tank, dealing heavy damage over 8 seconds and applying the [`Open Wounds`](http://beta.wowhead.com/spell=159178) debuff, forcing tank swaps.

`Pits` around the room should simply be avoided.

Frequently spawns `Fire Pillars` around the room that deal heavy damage if touched.

Occasionally `Fixates` a random ranged member and [rushes](http://www.wowhead.com/spell=158986) toward the player, dealing massive damage to any player he touches on the way.  The player **targeted** by `Fixate` should kite Kargath *through* a `Fire Pillar`, breaking the fixate and returning him to the tanks.

#### Crowd Group

Infrequently uses [`Chain Hurl`](http://www.wowhead.com/spell=159947), which causes Kargath to leap to the center of the room and begin the 6-second cast while knocking everyone back.  At the end of the cast, the nearest ~5 players will be thrown into the stands.

Ideally we'll want to send 1 healer plus 4 DPS into the stands as the nearest player to Kargath after `Chain Hurl`.  That Crowd Group will circulate around the stands, killing the enemies up top (careful of the bombs placed on the ground when they die) until all are dead.  **Taking too long to kill an agroed audience member can cause a player to be thrown back down below, so burst stuff down quickly!**

### The Butcher (2 tanks)

This entire encounter is all about the frequent use of [`Cleave`](http://www.wowhead.com/spell=156152) on the largest group of melee-range players, splitting the ~300k damage among all targets hit.

WeakAuras (for `Adjustment Pair` players only): http://voximmortalis.com/wiki/WeakAuras_Highmaul#The_Butcher

***

`Cleave` also applies [`Gushing Wounds`](http://www.wowhead.com/spell=156152), a physical and stacking DoT that causes **instant death** if a player reaches 5 stacks.

`Cleave` is cast every 5 seconds and because `Gushing Wounds` lasts 15 seconds, two groups of **`Cleave` Soakers** will be required to rotate (similar to Iron Qon's [`Unleashed Flame`](http://www.wowhead.com/spell=134628) attack in Throne of Thunder).

The Butcher gains ticks of 5 energy every 3 seconds, and upon reaching max (100) energy uses `Bounding Cleave`.  This knocks everyone back and after about 5 seconds, The Butcher will leap to the largest clump of players found and perform one more [`Cleave`](http://beta.wowhead.com/spell=156157) before returning to the tanks as usual.

The logical positioning for this boss can be seen below:

![](https://docs.google.com/drawings/d/1nbVtbipWyEwVJBZFvTFy3wqhqtTDDsCoydEi47qnavs/pub?w=960&amp;h=720)

We have the boss in the center of a equilateral triangle comprised of the 2 tanks at the top (stacked), and two evenly split melee groups on either side at the other two points (also stacked).  These two groups will be cycling the `Cleave` hits.

We also have the majority of range DPS and healers stacked up near max range, directly opposite the boss from the tanks.  Being along the center line opposite the tank position allows the range group to simply step forward to the assigned position following the knockback from `Bounding Cleave` and allows an easy soak of that extra ranged `Cleave` attack that immediately follows before the boss turns around and moves back to the central tank position.

#### `Cleave` Management

Notice that there is a position of (2) ranged players directly behind one of the melee stack groups.  These two people (known as the `Adjustment Pair`) will be effectively in control of the **entire `Cleave` process** and therefore effectively the fight as a whole.

All melee in the raid are split into two even groups (or as even as possible) to form the two `Cleave` Soak groups.  In addition to the melee split, we'll also have (1) healer permanently stacked in each `Cleave` Group to assist with healing and bump up the number of soakers slightly (this generates more total damage from `Gushing Wounds` but I think is worth it to have in-melee healers).

For example, if we have 7 melee DPS (as our current roster allows), groups will be split with 4 melee + 1 healer in `Cleave` Group A (as seen on the left side of the diagram) and 3 melee + ` healer in `Cleave` Group B, with (2) ranged also assigned and stacked with Group B (on the right).

This allows for a simple chain of events to handle `Cleave`:

1. `Cleave` Group A (4 melee + ` healer) and `Cleave` Group B (3 melee + 1 healer + 2 `Adjustment Pair` ranged) all start the fight stacked up in position.
2. Once Group B reaches 4 stacks of `Gushing Wounds`, the (2) `Adjustment Pair` ranged in the group step back a few yards (or Warlock portal out).
3. With the `Adjustment Pair` out of Group B, Group A now has the higher player count (5 vs. 4) and will receive all `Cleave` attacks.
4. The `Adjustment Pair` immediately steps back into Group B melee position when their `Gushing Wounds` stack drops, reverting the balance back in the favor of Group B (6 vs. 5) and repeating the process.
5. Since `Bounding Cleave` knocks players back and the `Cleave` that follows that can hit players at range, the range group in the far back will always be the majority of total grouped players and thus take the hit.

In the event that our melee DPS distribution is even, the simple solution is to add an extra ranged player to Group A on the non-adjusting side.

To further elaborate, I also noticed that `Gushing Wounds` has specific spell data listed for *Max Targets*:

```
10 - Raid Finder
4 - Mythic
5 - Default
5 - Heroic
6 - Normal
```

Again we'd need to test to be certain, but it's a safe assumption that this means that if `Cleave` hits a group of 10 people for example, `Gushing Wounds` will only be applied to the max target cap of players (~5-6 depending on group size).  

#### 30%/Frenzy

At 30%, The Butcher uses `Frenzy`, increasing damage by 10% and haste by 30%.  This **also** causes `Cleave` to occur 30% faster, or once every ~3.5 seconds instead of 5 seconds.  Strategically, nothing should change once `Frenzy` occurs, but it simply requires that the `Adjustment Pair` of players react that much faster to their changing status of gaining 4-stacks or losing `Gushing Wounds` so an extra `Cleave` does not hit Group A or themselves in Group B.

#### Tanking

The Butcher has a variety of melee attacks, but the essentials are that he duplicates his melee attacks on one tank to the other via [`Heavy Handed`](http://www.wowhead.com/spell=156135).  [`The Cleaver`](http://www.wowhead.com/spell=156143) attack is particularly important, as it can be avoided using active mitigation/dodge.

### Tectus (2 tanks)

Tectus requires proper positioning of environmental effects that can quickly limit the available space of the room while dealing with ever-multiplying quantities of those effects due to the `Shattering` effect, causing multiple Tectus clones to spawn throughout the encounter.

***

Tectus gains energy over time and upon reaching 100 energy, casts [`Tectonic Upheaval`](http://www.wowhead.com/spell=162475), dealing 300k damage to the raid over 12 seconds and healing Tectus by ~20% after completion.

[`Earthen Pillar`](http://www.wowhead.com/spell=162518) is probably the most important ability in the fight and is used when Tectus (or a copy) reaches 25 energy (while gaining energy, not while losing it).  `Earthen Pillar` creates a giant circle on the ground near ranged players and after a few seconds, a rock pillar emerges at that location, killing anyone in that area and most importantly, **closing off that area for the remainder of the encounter.**

[`Fracture`](http://www.wowhead.com/spell=163214) is a smaller version of `Earthen Pillar`, but is only a temporary spike under a player and does not permanently alter the layout of the room.

[`Crystalline Barrage`](http://www.wowhead.com/spell=162346) targets a random ranged(?) member, causing a line of pink clouds to emerge from Tectus and move toward the player.  Anyone standing in it takes heavy damage per second.  **However**, to reduce the area of the room covered in clouds at any given time, it may be worth testing if the player targeted by `Crystalline Barrage` can rush forward nearly into melee range next to the boss and **stand in place inside the cloud**.  *If* the cloud damage doesn't duplicate itself, it may be easier to heal that player through the damage than to cover a lot of the room with cloud and potentially see misc players taking hits from it instead.

#### Tectus > Shards > Motes

If Tectus is killed while casting `Tectonic Upheaval`, he will split into (2) Shards -- smaller albeit weaker versions of himself with the same abilities.

From there, if a Shard is killed during `Tectonic Upheaval`, the Shard splits into (4) Motes -- even smaller versions but again with the same abilities.  

#### Basic Adds

While Tectus himself is still active, a handful of smaller adds will emerge frequently.  All should be picked up by the offtank and **faced away** from the raid (due to conal attack of [`Earthen Flechettes`](http://www.wowhead.com/spell=162968)).

The **offtank** that is not tanking Tectus should be *certain* to be the player to soak up [`Gift of Earth`](http://www.wowhead.com/spell=162895) a swirling ability cast by the Night-Twisted Earthwarper.  Allowing this to hit Tectus gives him 10 stacks of [`Accretion`](http://www.wowhead.com/spell=162288) (+50% damage), while instead of the offtank soaks it, the offtank gains [`Petrification`](http://www.wowhead.com/spell=162892) for 30 seconds.  `Petrification` is a minor slow but more importantly, *if Tectus melees the `Petrified` offtank*, Tectus will heal himself ~20% (as well as gain a stack of `Accretion`.

#### Tactics

The simplest method to handle the space we're given in the room without limiting ourselves by spawning poorly-placed Earthen Pillars is to keep the boss toward the middle of the room slightly, but a few seconds before Tectus (or any Shard or Mote) reaches 25 energy, have all the ranged/healers stacks up on the outside wall, ideally on the edge of an already existing Earthen Pillar.  Once the Pillar spawns, we have another X seconds (depending on number of Tectus' active) before the next cast, and are free to move about until that occurs.  **The key is to always be near the walls and existing Earthen Pillars when the next cast occurs.**

Beyond that positional tactic, DPS order should be as follows:

1. Tectus first of course, killing him during second or third `Tectonic Upheaval`, while killing off adds ASAP when they appear.
2. Split tank both Shards on top of each other to maximize cleave damage, but DPS should **focus** on one single Shard to get it down ASAP.  Ideally we can kill this first shard during the first cast of `Upheaval`.
3. It seems that the `Upheaval` from the dual Shards is the most dangerous moment of the raid damage, so personal and/or raid cooldowns are best used there.
4. Once Shard #1 dies, DPS cooldowns/Bloodlust should be blown to kill off the first (4) Motes as quickly as possible.  **This moment is the DPS check, and killing all (4) initial Motes before they begin `Upheaval` will be crucial to our success.**
5. After the first (4) Motes are dead, we're only left with the remaining (1) Shard, so the process repeats but missing DPS cooldowns for round two on the Motes is not as important with much lower damage potential due to fewer bosses active.

### Brackenspore (2 tanks)

This fight has a reasonable number of moving parts, but is primarily about handling creep spread, interrupting Flesh-Eaters throughout, and efficiently swapping DPS targets throughout the encounter.

***

#### Fungus

* Mind Fungus - Priority target for DPS.  Casts a massive haste debuff.
* Spore Shooter - Priority target for ranged DPS.  Targets random player with [`Spore Shot`](http://www.wowhead.com/spell=160180), dealing moderate damage in a small radius around that player.  Stay away from others if targeted.
* Fungal Flesh-Eater - Big off-tank mob that deals increasing damage the longer it remains alive.  Most importantly, casts [`Decay`](http://www.wowhead.com/spell=160013) every ~10 seconds, requiring precise interrupts.  Failing to interrupt even one `Decay` could mean a wipe, as the damage starts at around 160k to the raid and increases as the Fungal Flesh-Eater gains stacks of [`Flesh-Eater`](http://www.wowhead.com/spell=159972).

#### Mushrooms

* Living Mushroom - Once healed to full, provides massive healing per second to players within 20 yards.  The Mushroom's health will decay rapidly once fully healed, so eventually it must be left to die completely.
* Rejuvenating Mushroom - Also once fully healed, provides 30% haste and 5,000 mana per sec regen within 20 yards.

#### Creeping Moss

Throughout the fight, patches of [`Creeping Moss`](http://www.wowhead.com/spell=163590) will appear randomly around the room and begin to spread and grow rapidly, dealing damage/slowing players that touch it and healing enemies within it as well.

Similar to the Dreadflame mechanic from Heroic Ragnaros, `Creeping Moss` can be destroyed by a couple people that are utilizing the [`Flamethrower`](http://www.wowhead.com/spell=163663) special ability.

**Staying on top of new `Creeping Moss` spawns and destroying the patches quickly before it spreads is probably the most important aspect of this encounter.**  Due to the high movement involved in this job, this is best suited for players with strong mobility (Hunters and Monks come to mind).

We'll have to test it to determine the intricacies, but there is a special energy bar associated with using the Flamethrower, and if the energy is maxed out, a 10-second cooldown is incurred.  There is likely a happy medium of use to prevent totally maxing the energy accidentally.

#### Tanking

Tank swaps should occur between the boss and the currently active Flesh-Eater after the Brackenspore tank reaches **5 stacks** of [`Rot`](http://www.wowhead.com/spell=163241).

Additionally, the boss himself uses a very dangerous ability called [`Necrotic Breath`](http://www.wowhead.com/spell=159220) on the tank (and anyone in front, so watch the facing) that deals ~50k nature damage per second and most importantly, reduces healing on the tank during that 5-second period by 99%.  **Tanks and Healers: This means absorb effects should be cast in the 2-second CAST TIME before the breath hits, and otherwise cooldowns should be used on the tank to mitigate damage.**

#### Infesting Spores

Every ~90 seconds (when the boss reaches full energy), he will cast [`Infesting Spores`](http://www.wowhead.com/spell=163242), a 10-second channel that stacks a 3-second DoT on the raid that deals 4,000 damage per second (per stack).  Thus the total unmitigated damage is **300,000** including the damage as the buff is stacking up plus the final two ticks at the maximum 10-stack: 
```
n+2n+3n...+xn = nx(x+1)/2
thus
4000*10(10+1)/2 + 4000*10*2 = 300,000
```

There are two possible methods to deal with this ability:

The first is simply to heal through the damage and use cooldowns for survival.  Given our skill level and the difficulty, this shouldn't be an issue.

The second option (which I suspect will be utilized for Mythics where the per-tick damage goes up to 7,000 and thus total damage is 525k) would be to take advantage of the **Living Mushroom** activation by saving a Mushroom until just before the boss reaches full energy, spamming it up to full health, and triggering the massive healing that it provides for everyone within 20 yards.

### Twin Ogron (2 tanks)

This fight looks incredibly simple, with only a handful of mechanics revolving around the energy levels of the Twin Ogron.

Tank swapping **does not** seem necessary from what I can tell, so long as the Phemos tank avoids `Shield Bash` & `Shield Charge` from Pol, and the Pol tank avoids `Whirlwind` from Phemos.

***

#### Phemos

33 Energy - Casts [`Whirlwind`](http://www.wowhead.com/spell=157943) with a fairly large radius.  Phemos may(?) be mobile during this time as well, requiring the Phemos tank to soak the damage (and thus debuffs).  Everyone else should obviously just stay away.

66 Energy - Casts [`Enfeebling Roar`](http://www.wowhead.com/spell=158026), requiring most of the raid to be stacked up the debuff effectiveness across all players within 20 yards.  **@Tanks::** This ability has about a 3-second cast time, so if possible it may be worthwhile to have the Phemos tank dash away, out of the 20-yard range, before this ability hits.  Given that the next major ability from Phemos is one where we want him in the corner, moving in that direction may be ideal, as avoiding this debuff means avoiding a 10-20% damage taken debuff for the next 10-20 seconds.

100 Energy - Throws both his weapons to the ground, one directly ahead of him and one directly behind approximately 15 yards in either direction.  These weapons remain stationary and unleash waves of [`Blaze`](http://www.wowhead.com/spell=158241) fire that travel around the room.

Since the weapons are thrown out at a known time (100 energy on Phemos) *and* they are thrown based on his **position and facing**, the flames can largely be avoided by moving the boss into a cubby in the room prior to 100 energy and facing him parallel to the wall (his left or ride side against the wall essentially).

#### Pol

33 Energy - Casts [`Shield Charge`](http://www.wowhead.com/spell=158136), rushing toward a random raid member after a short wind-up period, dealing damage based on distance traveled.  Everyone should watch the boss to see where he's charging and sidestep heavily during this period.

66 Energy - Casts [`Interrupting Shout`](http://www.wowhead.com/spell=158102), dealing moderate damage but more importantly interrupting and silencing for 6 seconds if a player is casting at the time.

100 Energy - Casts [`Pulverize`](http://www.wowhead.com/spell=158385), which is a series of three increasing attacks.

Pulverize #1: Deals damage to players within 3 yards of any other player.  **Spread out for this first cast.**
Pulverize #2: Drops a few rocks from the ceiling.
Pulverize #3: Drops a one huge rock, dealing more damage the closer to the impact a player is.

#### Boss Distance & Kill Priority

If the bosses are moved ~15+ yards apart, they will begin to gain increasing haste based on that distance.  It seems that the bosses are safe to be kept on top of each other in nearly all circumstances, except for during two specific abilities:

* When Phemos gains 33 Energy and uses Whirlwind, then obviously the Pol tank will need to be out of range of that.
* When Phemos gains 100 Energy and uses his weapon throw, then the Phemos tank will need to have pulled Phemos away into the corner.  We could technically move Pol with Phemos during this setup period for Phemos' weapon throw, but it seems more hassle then it's worth.

### Ko'ragh
