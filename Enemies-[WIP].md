Here are what the stats for each monster mean:
* Name(s): The name(s) commonly used or known for the creature
* Mod: What mod it comes from, or if it is vanilla
* Appearance: How it looks
* Power Level: How much Monster power the creature takes up. Generally later game moons have more power, meaning more things can spawn, and monsters with larger power occupy more space in the pool
* Spawn Cap: Max spawn limit of the creature normally
* Spawn No: How many of this creature spawn in at once
* Time Spawn Curve: How the spawn rate of the creature is affected by the time of day. If unspecified, then the enemy spawns in the Indoor pool. If it says "Daytime" or "Outside", that is the morning and night-time spawns respectively.
* Group Spawn Curve: How the spawn rate of the creature is affected by how many of it's fellow same-monsters are alive currently. If its N/A, then how many are currently alive doesn't affect it.
* Health: How much damage is needed to kill it, in terms of Shovel hits
* Body Value: How much it's body sells for, if it drops one. Invincible enemies can still drop a body if killed via Seamine Gal, but not from being eaten by Earth Leviathans.
* Damage: How much damage it deals to players, in terms of player HP
* Behaviour: The general AI of the creature. For a more comprehensive breakdown of the AI, usually the vanilla wiki pages / mod pages cover it better.
* Most Common Moon(s): The most common moons they spawn on. Note the percentages are approximations and based on the v1.3.8 of the main pack, and can change a lot between releases, but should roughly stay about the same.
* Modpack Changes: A list of things that our modpack does that alter the behaviour or stats of a creature compared to its vanilla counterpart / default mod configs
* Strategy/Summary: How you can play around / deal with the creature

# Key Notes
Other miscellaneous information relating to how enemies work.
* Patrol AI - A type of AI where the enemy gradually explores more "AI Nodes" around the map. Usually, they will go to the nearest node on one side, then the nearest node in the opposite direction, then go back and go 1 node _further_ than they did before in the first direction, repeating this until they eventually explore the entire map.

# Inside Enemies

## Low-Threat Enemies
Enemies that generally don't pose a big threat and can often be ignored. Do not underestimate them however; Low-Threat enemies are often very capable of causing serious harm or killing players that don't pay attention to them, its just that the conditions for them to be able to kill a player are often very specific and require direction action from the player, rather than the entity seeking out the player themselves.

<details>

<summary>Snare Flea</summary>

* Name(s): Snare Flea, Centipede
* Mod: Vanilla
* Appearance: A large red/beige centipede, either found running across the floor or attached to a ceiling.

<img width="516" alt="image" src="https://github.com/user-attachments/assets/1f5e9845-5898-44ce-8d05-5ce0448d2e36" />

<br>

<img width="516" alt="image" src="https://github.com/user-attachments/assets/5c2b54d2-6a5f-421f-95d9-fe9e25fc3077" />

* Power Level: 1
* Spawn Cap: 4
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Can open doors: Yes
* Health: 3, 1% chance to be instakilled by a LethalHands punch
* Body Value: 15-30
* Damage: 10
* Behaviour: Upon spawning, it will roam around the facility looking for a suitable ceiling to latch onto. During this phase, it seems unable to actually attack or latch onto a player. Upon finding a ceiling, it will then stick itself to the ceiling and lay still. Upon a player going underneath it, it will drop down on them, either attaching itself to their head and impairing their vision, or hitting the floor and then chasing the nearest player to try to get on them. Once on a player, it will then begin to damage them overtime, either until the player is dead (critical in Solo), or until someone hits it with a shovel which will knock it off. In both cases, it will then run away and try to find another ceiling to latch onto. If the player it is attached to teleports out of the facility or uses an exit, the Snare Flea is instantly killed.
* Most Common Moon(s): Assurance (18% inside), Experimentation (13% inside), Arcadia (12% inside)
* Modpack Changes:
> * Can mimic player voices
> * Drops a body on death
> * Has a 1% chance to die to LethalHands punches
* Strategy/Summary: Snare Fleas are always best killed on sight as soon as possible so long as you have a shovel, as they are relatively easy to kill, and can otherwise pose a threat later if not dealt with. A single Snare Flea can very easily kill an unprepared player, especially if they are unlucky enough to not have a shovel on them to pickup and what it off, an ally to help, or near an exit. Other strategies to fight Snare Fleas include purposefully setting it off and getting it to chase you all the way to an exit, letting it get on you, and then immediately exiting to kill it, or having an ally ready to teleport you.

</details>

<details>

<summary>Hoarding Bug</summary>

* Name(s): Hoarding Bug, Loot Bug, Lootbug
* Mod: Vanilla
* Appearance: A small green bug, with 4 legs, little pincer hands and red eyes. It walks around whilst passive, and flies when aggro'd.

![image](https://github.com/user-attachments/assets/47cd2969-1907-4269-a5a0-5c69d93c40d1)

* Power Level: 1
* Spawn Cap: 8
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day. Has a chance to spawn as an Infestation, replacing most of the initial enemies on the moon with Hoarding Bugs.
* Group Spawn Curve: Slightly increases its chance from 1x --> 1.1x when between 0-3 are alive, then gradually goes down to 0.5x between 3-10 being alive
* Can open doors: Yes
* Health: 3
* Body Value: 15-30
* Damage: 30
* Behaviour: Patrols around the interior, gradually exploring further, and taking any scraps it finds back to it's nest. When it sees or hears a player near its nest, it will run back to it and guard it. It becomes hostile upon being attacked, upon a player picking up a scrap it deems as "their" own, or when a player hangs around them or their nest too long. It can become passive again when given a scrap. When holding scraps or items, it may attempt to use them at random (Dice are blacklisted except for in the Challenge packs). It may enter/leave the facility at random. When aggro'd, they fly at the player and orbit around them, swopping in to attack.
* Most Common Moon(s): Assurance (15% inside), Atlantica (12% inside, 32% outside), Derelict (12% inside, 14% daytime), Solace/Adamance/Valunarion (11% inside)
* Modpack Changes:
> * Drops a body on death
> * Can use items at random it is holding
> * Can Enter/Leave the Facility at random intervals
> * Can disperse away from its nest when others are nearby to prevent crowding
> * Can sometimes spawn outside on some moons
* Strategy/Summary: Whilst not very dangerous on their own, Hoarding bugs become much more problematic in numbers or when one unexpectedly turns hostile. They can finish off a weakened player or waste a more healthy player's health before having to deal with more dangerous threats. They also are relatively easy to kill on their own, and their tendency to steal scraps all culminates in it being best to kill them as soon as possible to prevent further issues. In some cases, it might be advantageous to leave them alive (assuming you are able to kill them) if players are struggling to find scraps, as they will naturally find more and bring them to the nest, from which they can then be killed and stolen from later.

</details>

<details>

<summary>Hygrodere</summary>

* Name(s): Hygrodere, Slime, Blob
* Mod: Vanilla
* Appearance: A large, flat, stretchy blue-ish mass of slime that is mostly circular but contorts its shape to fit the environment.

<img width="516" alt="image" src="https://github.com/user-attachments/assets/b8c4c98c-db6b-45fc-a8e2-a0c1dd37ff6e" />

* Power Level: 1
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Can open doors: No
* Health: Invincible
* Body Value: N/A
* Damage: 35, rapid
* Behaviour: Will slowly move towards the nearest player, or if all players have left the facility, then the last area where a player was seen. They are omniscient (can sense players across the entire map), leading to them camping exits as thats often where players are last seen. They react slightly to being hit, speeding up slightly, and begin jiggling and moving much faster if a Boombox is turned on nearby, which also makes them passive whilst active.
* Most Common Moon(s): Gorgonzola (18% inside, 13% outside), Atlantica (10% inside), Experimentation (8% inside)
* Modpack Changes:
> * Can mimic player voices
> * Boombox is patched to correctly make it passive
* Strategy/Summary: If possible, slimes should always just be shut behind a door somewhere to then prevent issues with them camping exits. However, their slow movement speed can make this annoying and time consuming. Checking for "Nearby activity detected" can help when entering to prevent dying to a slime, but in general just paying attention to how close one is to an exit, and how long its been since someone has entered can help players avoid stepping in to one. Besides exit camping and sometimes blocking paths in very narrow interiors, slimes are only deadly when combined with other enemies or traps, as the become much harder to avoid. Enemies can also push slimes if they get in the way, which can cause them to move much faster than expected.

</details>

<details>

<summary>Spore Lizard</summary>

* Name(s): Spore Lizard, Puffer
* Mod: Vanilla
* Appearance: A large green lizard with no eyes and a large mouth, that releases a pink cloud of mist when startled.

<img width="516" alt="image" src="https://github.com/user-attachments/assets/be805064-952c-4bd7-aada-fdd6e693911b" />

<br>

<img width="516" alt="image" src="https://github.com/user-attachments/assets/144f458f-ed3f-45f5-82d8-a3720122cd0f" />

* Power Level: 1
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Can open doors: Yes
* Health: Invincible
* Body Value: N/A
* Damage: 20
* Behaviour: Spore Lizards will roam around the facility randomly, regardless of where players are. If they encounter a player, they will hiss and try to run away, avoiding players as best as they can. They often however get stuck or cornered, resulting in them releasing a spore cloud which impairs vision, or even biting players that remain close to them. They also like to wander outside and back inside.
* Most Common Moon(s): Solace (22% outside), Atlantica (7% inside)
* Modpack Changes:
> * Can spawn outside on some moons, such as Solace
> * Can Enter/Leave the Facility at random intervals
* Strategy/Summary: Spore Lizards are largely harmless and can usually be ignored, only being an issue in tight spaces with other enemies around. They're so harmless it is not worth the effort usually to try to contain them. Due to their habit of leaving/entering the facility periodically, they can actually be used by players to help locate exits when lost. The Spore cloud has no effect on enemies.

</details>

<details>

<summary>Butler Bees</summary>

* Name(s): Butler Bees, Mask Hornets
* Mod: Vanilla
* Appearance: A small, loud swarm of brown-reddish insects, almost packed into a ball
* Power Level: 2 (No effect unless it spawns via a vent)
* Spawn Cap: 1 (No effect unless it spawns via a vent)
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Can open doors: No
* Health: Invincible
* Body Value: N/A
* Damage: 10
* Behaviour: They spawn immediately whenever a Butler is killed. They slowly fly towards the nearest player in range, dealing a fair amount of damage to any player caught in them.
* Most Common Moon(s): N/A, same as a Butler's moons
* Modpack Changes:
> * Cannot open doors anymore, meaning it can be trapped more easily
* Strategy/Summary: Since they spawn from killing a Butler, care must be taken as to where/when a Butler is killed so the Bees can be handled more easily. As they cant open doors, killing a Butler inside an explored area that has a door to seal the bees in is ideal, though the bees can be easily baited over into a room. However, if it is an interior with no doors, such as the Flesh interior, all players can really do is avoid the bees as best as possible, sprinting away from them. Avoid running out of stamina near them, as they can rapidly deal damage and bring players to critical, preventing an escape.

</details>

<details>

<summary>Boomba</summary>

* Name(s): Boomba, Roomba, Moving Landmine
* Mod: LethalThings
* Appearance: A small round Roomba (disk-shaped floor cleaning robot) with a flashing red light and small searchlight in front, making periodic beeping noises

<img width="516" alt="image" src="https://github.com/user-attachments/assets/ffe9f62c-1cb8-48ff-9cf7-9481d9bd7842" />

* Power Level: 1
* Spawn Cap: 4
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Health: Invincible, but blows up upon being stepped on
* Body Value: N/A
* Damage: Same as a Landmine
* Behaviour: They roam around randomly with a small sight range, but once they see a player they slowly chase them. Upon being stepped on, they explode, with the same lethality of a Landmine. A few heavier enemies such as Thumpers and Coilheads can set them off as well.
* Most Common Moon(s): Assurance (10% inside), Experimentation (8% inside)
* Modpack Changes:
> * Can be setoff by some enemies running over it
* Strategy/Summary: Boombas are best either killed immediately, or kept around to be used against another enemy. Generally if you pay attention and manage stamina, they will be unable to sneak up on you and kill you. They can be safely detonated by sprinting over them and then jumping after to ensure you are out of range (Be careful there is no obstructions above you that can catch you and cause you to remain in the blast radius). This same tactic can timed when a killable enemy is nearby to kill it. This is especially effective against enemies that have lots of HP, as close range explosions always instakill.

</details>

<details>

<summary>Aloe</summary>

* Name(s): Aloe
* Mod: Biodiversity
* Appearance: A chunky green humanoid with white eyes and dark green spikes, that can be seen huddling around with a crouch, or going prone on the floor whilst stalking. When it is in it's kidnapping phase, it has glowing yellow marks on it.

<img width="516" alt="image" src="https://github.com/user-attachments/assets/d978b6db-ca0e-42df-aa30-92ecd24859b5" />

* Power Level: 1
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: Low at the start of the day, peaks at 1x 1/3 through the day, gradually falls off to 0 at the end of the day
* Group Spawn Curve: Normal between 0-1 alive, then gradually drops off at 2, and becomes very rare once 3 are alive. No effect since they are capped at 1.
* Health: 6
* Body Value: 70-80
* Damage: 25 (Instakill if enraged during kidnap phase)
* Behaviour: They behave similarly to a bracken; roaming around out of sight of players, attempting to sneak up on them, albiet at a much higher speed. If all players inside are on full health, it will do it purely to observe them, will run away when looked at, and contact with them will do nothing. They will however slap back if attacked. However, once a player has taken any amount of damage, the Aloe will instead attempt to kidnap said player, sneaking up on them to try to drag them away to its "spot". Upon doing so, it will then heal the player up to full. During the dragging phase, the player is immune to damage and targetting from other enemies. Whilst captured, a player can escape by mashing space. Upon doing so, the Aloe will stop for a bit, before slowly chasing the player again. It's apperance changes, growing yellow glowing horns. It is much slower than during the initial kidnap phase, but it will relentlessy pursue the player and try to bring them back. Damaging the Aloe during this phase will cause it to be enraged, whereby it will instakill players it comes into contact with. If the player escapes, the Aloe will return to its original passive state, and will only true to kidnap if the player goes below full health again.
 
* Most Common Moon(s): Vow (10% inside), Sorrow/March (6% inside)
* Modpack Changes:
> * Can mimic player voices
> * Moves much faster than usual whilst roaming and stalking, but moves slower during the kidnap phase
> * Drops a body on death
* Strategy/Summary: 
Anytime an Aloe is seen, it is advised for players to avoid taking any damage, and if they do, then to always keep checking behind them, much more frequently than they would for a Bracken as the Aloe is more persistent. If grabbed, the player will need to keep trying to run away from the Aloe to find the nearest exit to escape. Since it can instakill when enraged, combat against it is not advised once it begins it's kidnapping phase. The benefit of the Aloe however is that it can heal a player to full, and players are immune to damage whilst being kidnapped, so anytime a player feels threatened whilst trying to escape, they can always let the Aloe grab them to bring them to safety and restore HP, at the cost of being back at the den again. Healing to full will not prevent the Aloe from chasing however, as it won't lose the target until they manage to escape on full health.


</details>

<details>

<summary>Prototax</summary>

* Name(s): Prototax, Penis thing, weird mushroom thing
* Mod: Biodiversity
* Appearance: An almost phallic shaped simple alien creature with 4 legs, white body and a purple tip

<img width="516" alt="image" src="https://github.com/user-attachments/assets/9656ce13-a091-4fec-8641-b632a0ed12b6" />

* Power Level: 0.5
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: 1x when none are alive, gradually decreases to 0x leading up to 10 being alive
* Health: Invincible
* Body Value: N/A
* Damage: 20 (Spore Cloud)
* Behaviour: They roam around randomly, and only react to being hit. When hit, they release a pink cloud of damaging spores.
* Most Common Moon(s): Solace (27% outside)
* Modpack Changes: N/A
* Strategy/Summary: It can largely be ignored, only mattering if you attack it or an enemy runs into it. The Spore Clouds released actually damage players and enemies alike, which is different to the Spore Lizard cloud, which only impairs vision. The Prototax therefore could be used in tight spaces to create an area of denial for enemies.

</details>

<details>

<summary>Jimothy</summary>

* Name(s): Jimothy, Forklift, Transporter
* Mod: CodeRebirth
* Appearance: A yellow forklift with a matching colour robot with a hardhat sat in the driver seat, with rotating flashing orange hazard lights.

<img width="516" alt="image" src="https://github.com/user-attachments/assets/96556d32-aaa6-449e-990e-6e293da60276" />

<br>

<img width="516" alt="image" src="https://github.com/user-attachments/assets/53bb6b79-b13a-41f5-bdc5-b12ce5593f89" />

* Power Level: 1
* Spawn Cap: 4
* Spawn No.: 1
* Time Spawn Curve: 2.5x at first 1/4 of the day, rapidly falling off to 0x at 1/3 of the day and remaining there
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: N/A
* Damage: N/A
* Behaviour: They seek out Traps and Crates/Safes at random, picking one anywhere in the map (inside or outside), drive to it, pick it up, and then move it to a random location, both inside and outside. If they drive into a player, they can push them through the map, killing them. If attacked, they stutter briefly and then increase their speed slightly.
* Most Common Moon(s): Valunarion (12% inside + reduced power level, 26% daytime + reduced power level), Derelict (3% Inside, 7% daytime)
* Modpack Changes:
> * Spawns in pairs on some moons
> * Can spawn outside on some moons
> * Power Level is reduced
> * Will not spawn during a Solar Flare
* Strategy/Summary: Jimothy is an agent of chaos, not one that players can really take advantage of or get rid of. Rather, you must play around whatever Jimothy decides to do. By Jimothy being present, the main things to note is that no trap is "set" in its spot, it can move randomly at anytime, which can be beneficial or detrimental depending on where placed. However, many combinations can be extremely deadly, such as Beartraps indoors in tight corridors, or turrets placed outside in wide areas. Jimothy also has a habit of placing large traps like SAMs directly in front of corridors or doorways, completely blocking them off. The only strategy you can alter around Jimothy is to prioritise looting crates/safes as soon as possible, as the likelyhood of him taking it indoors and making it harder to locate and retrieve is high.

</details>

<details>

<summary>Bell Crab</summary>

* Name(s): Bell Crab, Bell Mimic, Fake Bell
* Mod: Surfaced
* Appearance: A small blue crab with orange pincers that hides under a Bell that looks identical to the Bell scrap.

<img width="516" alt="image" src="https://github.com/user-attachments/assets/5216f73b-1b7c-4b4a-a51e-172c90e65898" />

<br>

<img width="516" alt="image" src="https://github.com/user-attachments/assets/4b64f48b-f8f7-4943-acc1-807be09288bc" />

* Power Level: 0.5
* Spawn Cap: 5
* Spawn No.: 1
* Time Spawn Curve: 1x at the start of the day, rising to 1.7x by 2/3 of the day, and then falling off to 1x again by the end of the day
* Group Spawn Curve: 1x when none are alive, gradually decreasing by 10% for each one alive, down to 0x when 10 are alive
* Health: 3
* Body Value: 80-112
* Damage: 10
* Behaviour: They spawn in and then go idle, giving off the appearance of a Bell scrap. When picked up, they begin rapidly pinching players until dropped, where they then quickly scuttle away, before stopping and appearing like a scrap again. Upon being struck, they yelp and scuttle away to a new spot, until the final time kills them.
* Most Common Moon(s): Aquatis (6% inside), Gorgonzola (5% inside)
* Modpack Changes: N/A
* Strategy/Summary: In general, if you have a shovel, its always a good idea to smack a bell before picking it up, especially if it looks like its in a suspicous spot. When it runs away, pay attention to the direction it runs, so you can find it and strike it again. If you don't have a shovel, you dont have any way of killing / looting it effectively.

</details>

<details>

<summary>Mantis Shrimp</summary>

* Name(s): Mantis Shrimp, Shrimp
* Mod: Surfaced
* Appearance: A bright blue/green Mantis Shrimp (Large shrimp with white eyes)

<img width="516" alt="image" src="https://github.com/user-attachments/assets/8daa8dc8-abcf-4f44-a58a-68ce68db1d2a" />

* Power Level: 0.5
* Spawn Cap: 8
* Spawn No.: 2
* Time Spawn Curve: 0.5x at the start of the day, peaking at 1x at 1/5 through the day, gradually falling off to 0x by the end of the day
* Group Spawn Curve: 1x when none are alive, gradually decreasing by 10% for each one alive, down to 0x when 10 are alive
* Health: Invincible
* Body Value: N/A
* Damage: Instakill
* Behaviour: They spawn in pairs and roam around randomly, with a small cone of vision in front of them. Upon seeing a player, they freeze and remain still and give off a low growling noise. If touched or attacked at anytime, even when roaming or when watching another player, they will punch and instakill the player touching them. After spending a while watching a player, they slowly begin backing up.
* Most Common Moon(s): Aquatis (11% inside, 12% daytime) Atlantica (10% inside, 30% outside)
* Modpack Changes:
> * Can spawn outside on some moons
> * Spawns in slightly smaller groups
* Strategy/Summary: Mantis shrimps are more like a mobile hazard rather than an enemy. They do not seek out players in any way, they just kill players that touch them. They should be treated as mobile landmines, with caution taken to go around or carefully jump over them at all times. Generally, they don't walk into players, as upon seeing one they freeze. However, sometimes their vision can be poor and they can accidentally walk into a player and kill them, so caution should always be taken around them. They are particularly deadly in tight spaces, or outside inside foliage where they might be harder to spot.

</details>

<details>

<summary>Locker</summary>

* Name(s): Locker
* Mod: Locker
* Appearance: A motionless, slightly tall, black, rectangular shaped robot with wheels, that emits a bright orange light and sparks when it opens and charges at a player.

<img width="516" alt="image" src="https://github.com/user-attachments/assets/fc1b0bee-a573-4997-8286-e97fc5075057" />

<br>

<img width="516" height="825" alt="image" src="https://github.com/user-attachments/assets/af2cc743-9692-4cee-833e-c06860300f53" />

* Power Level: 1
* Spawn Cap: 4
* Spawn No.: 1
* Time Spawn Curve: 1x at the start of the day, gradually falling off to 0x by the end of the day
* Group Spawn Curve: N/A
* Health: Invincible, though they die if 2 crash into each other
* Body Value: N/A
* Damage: Instakill
* Behaviour: It remains completely still at the Vent it spawns at until triggered. It is triggered by lights, such as from a flashlight, being scanned, or the Apparatus being held. It will then open, turn to the source, and charge at it, instaklling any player or killable enemy caught in the way. Upon reaching the source, it has a 33% chance to lunge at the nearest player again, which can repeat infinitely. When it kills players or enemies, no body is left behind to collect. If 2 Lockers collide, they kill each other.
* Most Common Moon(s): Experimentation (10% inside), Triskelion/Aquatis (6% inside)
* Modpack Changes: 
> * Can mimic player voices
> * Can setoff Mines and Big Berthas
* Strategy/Summary: Lockers are especially deadly when they surprise players, as players only have a small window to react to what's happening and dodge out of the way. They are naturally deadlier in dark spaces where you ideally would want to be using a flashlight, and in tight spaces where it would be harder to avoid them. Equally, lockers are also one of the easiest enemies to "trap", as they don't move on their own, so you can just scan them repeatedly to get them to move to a secluded area and forget about them. This is an especially good idea if you plan to take the Apparatus, as the light from it will cause nearby lockers to constantly lunge at the player holding it, making it very hard to escape with it.

</details>

<details>

<summary>SCP 999</summary>

* Name(s): SCP 999, 999, Slime, Friendly Slime, Yellow Slime
* Mod: SCP999
* Appearance: A small bright orange slime creature with a happy face

<img width="516" alt="image" src="https://github.com/user-attachments/assets/48d325a6-de0b-4541-925f-260d027ea1b7" />

* Power Level: 0
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: 0.5x at the start of the day, up to 1x by the end of the day
* Group Spawn Curve: 1x when none are alive, gradually decreasing by 10% for each one alive, down to 0x when 10 are alive
* Health: Invincible, though can be collected with a Jar
* Body Value: 100 (if placed into a Jar)
* Damage: 2 healing per second
* Behaviour: 999 will roam around looking for players and enemies alike. Upon encountering one, they will follow them and hug them closely, which is able to heal both players and enemies constantly. If a turret fires nearby, it will attempt to block the bullets. If a Maneater is crying, it will follow it and try to calm it. It can be collected using a Jar store item and brought to other moons.
* Most Common Moon(s): Secret Labs (6% inside), Experimentation/Solace (5% inside)
* Modpack Changes:
> * Nerfed healing to be much slower
* Strategy/Summary: Whilst 999 can be very beneficial, it can also be very dangerous. Noticeably, enemies get a much better deal as they are healed "1" a second in terms of enemy HP, which is equivalent to 1 shovel hit, whereas players are healed "2" in player HP, which is only 2/100 of a player's HP a second. Because of this, 999 effectively prevents killing of enemies nearby, which is bad when dealing with enemies that constantly damage the player that almost always out-heal the 999 healing (Lootbugs), and especially bad with enemies that can instakill (Nutcrackers). However, out of combat, 999 is nice to have for allowing players to slowly heal back up to full. Collecting 999 with a Jar is a good idea as well, as this means you can control when they are active to prevent issues with them healing enemies. Solo, 999 can be used as a way to get past turrets with no way to disable them.

</details>

<details>

<summary>Nancy</summary>

* Name(s): Nancy, Nurse, Nurse Robot, Healing Robot, Medic Robot, Medic
* Mod: CodeRebirth
* Appearance: A white/grey robot almost shaped like a Microscope, with a green cross on the front, with small surgical utensils and appendages, that slides around with wheels presumably underneath

<img width="516" alt="image" src="https://github.com/user-attachments/assets/ebe10800-ab45-4815-9b56-e938e3b376c6" />

* Power Level: 0.5
* Spawn Cap: 1
* Spawn No.: 2
* Time Spawn Curve: 0.5x at the start of the day, up to 1x by the end of the day
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: N/A
* Damage: 10 healing per "attack", or 20 damage per "attack" if the player moves during it
* Behaviour: It roams around randomly, largely ignoring players. However, once a player is below max health nearby, it will begin chasing them. Upon reaching them, if the player stays still, it will quickly heal them. If the player attempts to move whilst being healed, it will damage them more.
* Most Common Moon(s): 
* Modpack Changes: 
> * Spawns more commonly than usual early in the day
> * Lowered power level from 1 --> 0.5
> * Will not spawn during a Solar Flare
> * Now spawns in pairs
* Strategy/Summary: Nancy is fairly simple, in that it can be ignored when on full health, and is generally safe to use when damaged with no threats nearby, but is dangerous to use when being actively chased. In such situations, it is best to try to run away from said threat and Nancy at the same time. Nancy can also hurt players it attempts to heal if they move due to other factors, such as other entities pushing them, or even multiple Nancies pushing each other, so care must be taken in these situations.

</details>

<details>

<summary>Blue Lobster</summary>

* Name(s): Blue Lobster, Scary, Lobster, Meme Lobster, FEAR INCARNATE
* Mod: Surfaced
* Appearance: A small Blue Lobster, that disappears in a cloud of cartoony smoke

<img width="516" alt="image" src="https://github.com/user-attachments/assets/1fe492e2-872e-4893-b90c-9c72d60d777f" />

* Power Level: 2
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: 1x when none are alive, gradually decreasing by 10% for each one alive, down to 0x when 10 are alive
* Health: Invincible
* Body Value: N/A
* Damage: N/A
* Behaviour: Seeks out the nearest player in the facility, then stalks them from behind, playing random noises until looked at. Upon being looked at, it plays a silly noise and then poofs into smoke, reappearing at a random location and then repeating the process.
* Most Common Moon(s): Dine (0.85% inside)
* Modpack Changes:
> * Can mimic player voices
* Strategy/Summary: Besides sometimes startling or confusing players, the Blue Lobster doesn't do anything gameplay wise. All it does is add a little bit of extra confusion during tense moments.

</details>

<details>

<summary>Bagpipe Ghost</summary>

* Name(s): Bagpipe Ghost, Blue Ghost, Scottish Ghost, Phantom Piper
* Mod: Haunted Harpist
* Appearance: A cartoony blue-tinted Ghost carrying a Bagpipe

<img width="516" alt="image" src="https://github.com/user-attachments/assets/b6be1def-bc52-4bfa-8bd3-bb638fa09d9e" />

* Power Level: 1
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: Starts at 0.5x at the start of the day, gradually decreasing down to 0x by the end of the day
* Group Spawn Curve: 1x when none are alive, gradually decreasing down to 0.25x when 3 are alive, then going down to 0x leading up to 10 being alive.
* Health: 6
* Body Value: 200-350 (Bagpipes)
* Damage: N/A
* Behaviour: Slowly roams around, playing it's Bagpipes. Upon being startled via noise or taking damage, it will begin quickly flying away in the facility, seeking out the nearest exit. If it manages to escape, it will laugh and teleport once outside, despawning and losing the Bagpipes in the process. When startled, it will trigger nearby Enforcer Ghosts to turn aggressive.
* Most Common Moon(s): Auralis (5% inside), Solace/Rend/Dine (3% inside)
* Modpack Changes:
> * Reduced Bagpipe value down to 200-350 from 225-380
> * Massively reduced Bagpipe volume
* Strategy/Summary: Due to the high value of the Bagpipes, killing it as quick as possible is important to ensure they can be collected before it escapes. However, since it will enrage all nearby Enforcer Ghosts once triggered (Who are armed with shotguns, turn fast and shoot with almost no delay, using with at least 2 spawning) this can be extremely tricky. Your best bet is to continue chasing and smacking the ghost, hoping it leads you into immediate cover away from the Enforcer ghosts, who are luckily very slow. This makes dealing with the enemy much easier in tight spaces with lots of cover, as opposed to open areas. Alternatively, if you can obtain a shotgun prior (possibly from killing an isolated Enforcer ghost quickly), you could blast the Bagpipe ghost to kill it instantly. Other methods such as Rocket Launcher or Landmine could work too.

</details>

</details>

<details>

<summary>Scrap-E</summary>

* Name(s): Scrap-E, Janitor, Scrap Robot
* Mod: CodeRebirth
* Appearance: A small Wall-E like robot with a pair of treads, 3 glowing yellow eyes, a hardhat and 2 small arms.

<img width="516" alt="image" src="https://github.com/user-attachments/assets/126318c7-15eb-4da8-9b5b-63ba8694d989" />

* Power Level: 1
* Spawn Cap: 3
* Spawn No.: 1
* Time Spawn Curve: 1.5x at the start of the day, down to 1x by 1/4 of the day, falling off to 0x by the end of the day
* Group Spawn Curve: N/A
* Health: 6
* Body Value: 15-20
* Damage: 15
* Behaviour: It roams around sweeping the area, gradually expanding its search, looking for scrap. Upon doing so, it eats it and holds it inside itself. When killed, it drops all the scraps it is holding. When attacked, it will attempt to pickup and throw players away, dealing some damage to them.
* Most Common Moon(s): Oxyde
* Modpack Changes:
> * Restricted to only spawning outside on Oxyde
> * Will not spawn during a Solar Flare
* Strategy/Summary: There isn't much strategy for the creature outside of killing it immediately. If left alone, it will eventually locate and keep all scraps it finds hostage. If you are unlucky enough to not have weapon, nothing can be done to retrieve the items or prevent it from stealing more besides looting faster than it.

</details>

</details>

<details>

<summary>Peacekeeper</summary>

* Name(s): Peacekeeper, Minigun Robot, Army Robot, Tank Robot
* Mod: CodeRebirth
* Appearance: A bulky, large-ish dark-green military robot with 3 red eyes, a military cap, 2 minigun arms and tank treads, with a "peace" symbol spray painted on it in white

<img width="516" alt="image" src="https://github.com/user-attachments/assets/7ba10cb0-9598-403b-ac80-1864cd61de52" />

* Power Level: 2
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Health: 25
* Body Value: 40-80 (Ceasefire weapon)
* Damage: 80 (Melee), around 10~ per bullet
* Behaviour: Very slowly roams around and remains passive, until it witnesses a player enacting violence (it has a very far vision range). Upon seeing this, it turns hostile, alternating between driving towards them slightly faster and going for melee swings, and slowing to a crawl and spraying it's miniguns ahead, facing its target, repeating on loop. On death, has a chance to drop it's Minigun (Ceasefire) as a weapon.
* Most Common Moon(s):
* Modpack Changes:
> * Reduced Peacekeeper HP from 50 --> 25
> * Will not spawn during a Solar Flare
* Strategy/Summary: Peacekeepers are a powerful yet passive enemy. So long as you avoid hitting them or doing combat under their eye, they will be no problem to you, hence why they are "low-threat". However, should you choose to fight one to try to obtain its minigun, you are met with a decent challenge. The melee attacks of a Peacekeeper is fast, deals high damage and lots of knockback, often able to instakill players based on what they are launched into / off of. The minigun attack is also very deadly. The main way to fight one would be to spin around them, smacking them and darting away in a gradual hit & run process to avoid their melee, and strafe around their miniguns. A quicker way to deal with one would be the use of a well placed rocket launcher or landmine, but this is more situational. The bullet spray from the Peacekeeper also deals a high amount of damage to enemies, meaning enemies can be baited into its fire for an easy kill.

</details>

## Medium-Threat Enemies

<details>

<summary>Bunker Spider</summary>

* Name(s): Bunker Spider, Spider, Sand Spider
* Mod: Vanilla
* Appearance: A giant, beige/sandy coloured spider with black stripes / markings, often found perched on walls near webs

<img width="516" alt="image" src="https://github.com/user-attachments/assets/4dc1a819-6400-416f-be54-0ef19fa8b1e4" />

* Power Level: 2
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Health: 6
* Body Value: 40-60
* Damage: 30
* Behaviour: They have 3 phases, that being roaming, nesting, and waiting. When they spawn, they being roaming, looking for somewhere to nest and placing webs around randomly. If they encounter a player, they will freeze and stare at them. If the player approaches further, they will instead chase the player. If they locate a nesting area without being aggro'd, they will then setup webs around that area, then climb onto the ceiling and wait. If a player then comes near or touches a web anywhere on the map, they will aggro and run towards the player. Spiders are known to chase players for a while. Breaking a web will also aggro them.
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Drops a body on death
> * It creates larger, more elaborate nests and places more webs
> * Nests contain NPC human bodies, making it hard to tell if an ally has died to one or not
> * Increased move speed and health
> * Reduced contact damage
> * Is better at climbing walls and not getting stuck on Geometry
* Strategy/Summary: Spiders can either be left alone, or fought. When in their roaming phase, they are the easiest to deal with, as they just stand still and stare at the player until approached or attacked. They can also be easily baited by hitting/touching a web during any phase. Spiders webs can be broken with melee punches or using melee weapons. To fight spiders, players should sprint backwards and swing at them with a shovel, or use something like a berserk turret or landmine to kill them. When sprinting back from a spider, be careful to not run into a web. Generally, spiders can be outrun if the player has a moderate amount of stamina. When cornered, players can safely jump over spiders. Spiders however chase players for a long time and "know" where the player they are seeking is, not relying on sight like most other enemies, making them very relentless. Leaving the facility to give them time to go back to the nest is more advised. Spiders can also be shut behind doors, as they take some time to open them.

</details>

<details>

<summary>Thumper</summary>

* Name(s): Thumper, Crawler
* Mod: Vanilla
* Appearance: A slightly humanoid skin-toned creature with its lower half missing, crawling around on its chest and 2 stumps for arms, with a large toothy mouth and beady eyes

<img width="516" alt="image" src="https://github.com/user-attachments/assets/ddebd184-e55b-43bc-8bc7-bd680a5bc48d" />

* Power Level: 3
* Spawn Cap: 4
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Health: 4
* Body Value: 40-60
* Damage: 40
* Behaviour: Roams around the facility using standard "Patrol" AI. It has a limited cone of vision in front of it, but can see quite far away in that narrow cone. It will stomp around at a moderate pace, occasionally stopping and turning around as it continues it's search. Unlike most enemies, it will not aggro upon receiving damage, meaning it can be snuck up on and smacked from behind. Upon seeing a player, it will roar, stop all movement briefly, then begin charging, where it's speed will rapidly increase until it hits something or reaches it's target, where it will then lose momentum and repeat charging again. It can turn relatively fast when still, but struggles to turn when charging. When clos enough to a player, it will rapidly try to bite them. After not seeing a player for a while, the Thumper will roar again and return back to normal patrolling speed and behaviour.
* Most Common Moon(s):
* Modpack Changes:
> * Can setoff Big Berthas and Boombas
> * Drops a body on death
* Strategy/Summary: Whilst Thumpers can be avoided, the speed at which they sweep areas makes it more and more likely they will eventually end up finding the player. Thumpers can also spot players far away down corridors and roar outside of audible range, causing them to seemingly charge in out of nowhere, which will often kill players. Getting attacked by a Thumper by surprise usually results in death, as the first 2 hits are enough to put players on critical, basically guaranteeing the 3rd hit will kill them as they are unable to escape easily. Thumpers can also open doors quickly, preventing this from being an effective strategy. Thumpers are tricky to run away from, as on paper they are faster than players, but their poor turning speed combined with losing speed when they hit a surface means they can be lost by making many turns and forcing them to bump into obstacles. Thumpers, like spiders, can also be jumped over, which can work out nicely if they continue to then sprint further past the player, putting more distance between the two. Hiding in the corners of doorways is a double edged-sword, as sometimes this could mean the Thumper goes straight past, whilst other times it might immediately spot the player beside it in the corner and bite them. Overall, killing thumpers is the preferred way of dealing with them. If possible, the best method is to get behind them and keep smacking their body from behind, which prevents the Thumper from ever seeing or aggro'ing onto the player. Careful players can go behind the thumper as it rotates whilst patrolling, avoiding entering it's line of sight. Should the Thumper spot a player, running in and immediately smacking it to prevent it building up speed is a good idea, so long as you then keep backing up and smacking it, never giving the thumper too much distance to get a chance to build-up speed. Once as a high speed, Thumpers become impossible to hit head-on without also getting hit, so waiting until they bump into something is a good idea. Sending a Turret into Berserk right as a thumper is coming through is also a good way of damaging it.

</details>

<details>

<summary>Coil-Head</summary>

* Name(s): Coil-head, Coil, Mannequin, Statue
* Mod: Vanilla
* Appearance: A humanoid mannequin robotic creature with no arms and a "naked" body and bald head, with wires and pieces of metal connecting it together

<img width="256" alt="image" src="https://github.com/user-attachments/assets/96d3b0bc-3d8c-4f50-96c0-28f9b0f1c0bb" />

<br>
<br>

<img width="256" alt="image" src="https://github.com/user-attachments/assets/3a612da0-eb00-49f7-b7fd-5f48e5878232" />

<br>

(Gorgonzola Cheese Variant)

* Power Level: 1
* Spawn Cap: 5
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Health: "Invincible", but dies to 3 Knife Hits or some instakill forms of damage (E.g. Spike Traps)
* Body Value: 50-60 (Coil-head core), 30-70 (Coil-head Head)
* Damage: 90 (Melee), 80 (Explosion)
* Behaviour: Roams around randomly until it finds a player, where it will then sprint towards them and try to kill them on contact with high melee damage. Upon being seen by a player, it will freeze and not move until nobody is looking at it anymore. (Note that players looking at it that cannot path to it, such as players inside of the Ship, or just a very long distance away, will _not_ always stop it from moving). After chasing (or being watched) for 35s, they will "sleep" for around 15s. They can open doors, but take some time to do so. Upon being stabbed via a knife, they spark and then explode after a small delay. Their head can be taken during this brief period as a bonus scrap.
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Can set off Landmines, Boombas and Big Berthas
> * Is replaced 75% of the time by a Knight on SDM interiors when a Coil-head tries to spawn
> * Can be killed via a Butler Knife, causing it to explode and drop a scrap
> * It's head can be grabbed as an additional scrap once it begins it's death animation before exploding
> * Can be killed via instakill sources of damage, such as Spike Traps
* Strategy/Summary: Coilheads are very oppressive due to their speed and lethality. Trapping Coilheads is a high priority, as it is relatively easy + quick to do so, and completely negates them as a threat. Coilheads can be easily baited into a room to lock with a lockpicker or behind a security door, by watching them and looking away briefly to allow them to move closer. When trapping with a Lockpicker, it is important to keep looking at the Coilhead to keep it still, or else it will run up to the door to try to open it. Since this leaves the guarding player vulnerable to other enemies such as Brackens, it is advised to have a 2nd player around to help lookout for threats, and in general Coilheads are easier to deal with by having more people. If there are enough players on a team with nothing better to do and no easy way to trap it, a player can be put on duty to watch the Coilhead to prevent it attacking people. If caught by a Coilhead alone, it may be possible to backup whilst watching them to create some distance, particularly down long hallways, and then turning to sprint and shut doors behind it, to hopefully create some distance. Worst case scenario, you can sit and watch a Coilhead for a while until it falls asleep to buy some time to escape. Coilheads can also be baited onto Teleporter Traps easily to get rid of them temporarily. Be careful to not be trapped by Coilheads in a corner, as they can't be pushed, so a player fully cornered by one is effectively dead unless they can be teleported out. Coil-heads can either be baited under Spike Traps to be killed, or stabbed in the back with a Knife from a Butler. Doing so will cause them to explode on a random delay, but daring players can go in and try to grab their head as an extra scrap before they explode.

</details>

<details>

<summary>Knight</summary>

* Name(s): Knight, Statue, Coil-head
* Mod: ScarletDevilMansion
* Appearance: A small, stubby classic grey knight statue wiedling a pike, that "hops" around quickly as it moves instead of moving it's limbs

<img width="516" alt="image" src="https://github.com/user-attachments/assets/ba6b3976-81de-416f-abd3-8bc9ffeb068f" />

* Power Level: 1
* Spawn Cap: 5
* Spawn No.: 1
* Time Spawn Curve: N/A
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: N/A
* Damage: 90
* Behaviour: Behaves identical to a Coilhead. Has a 75% chance to replace a Coilhead whenever one spawns in one of the SDM interiors. When it spawns, it may replace one of the stationary decorate statues around the interior that match it's appearance. Seems to have a chance to follow players outside briefly.
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Can set off Landmines, Boombas and Big Berthas
> * Spawns in by replacing Coil-heads 75% of the time on SDM interiors
> * Can escape outside to chase players (Unintended bug from StarlancerEnemyEscape)
* Strategy/Summary: The strategy is identical to that of a Coilhead, besides the fact they can't be killed with a Knife or Spike Traps. Players in the SDM interior should always be weary of the statues nearby in case any of them randomly come alive as a Knight. The fact they can chase players outside means players should always turn to face the entrance once they have left to prevent any that do from chasing them further.

</details>

<details>

<summary>Rolling Giant</summary>

* Name(s): Rolling Giant, Moist Critical
* Mod: RollingGiant
* Appearance: A creepy dark statue of a man with a long dark beard, sunken black eyes and skin-tone face, with its arms stuck to its side outwards with flowers growing on them, with wheels for it's feet

<img width="516" alt="image" src="https://github.com/user-attachments/assets/4416c77b-28a9-4caf-af06-1517ad174308" />

* Power Level: 1
* Spawn Cap: 3
* Spawn No.: 1
* Time Spawn Curve: (Inside) 1x at the start of the day, gradually increasing to 1.3x by 1/3 of the day, then going back down to 1x by 2/3 of the day
(Outside) 1x at the start of the day, increasing to 1.1x by 1/4 of the day, then shooting up to 1.5x between halfway across the day and 3/4 of the day, then going down to 1x again by the end of the day
(Daytime) 1x at the start of the day, increasing to 1.5x 1/4 through the day, then gradually falling off to 1x again by the end of the day
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: N/A
* Damage: 90
* Behaviour: Has 3 AI types: "Coilhead", "Reverse-Coilhead" and "Fake-Coilhead". "Coilhead" behaves identical to a Coilhead, besides the fact Rolling Giants cannot be killed via Spike Traps or Knives, and Rolling Giants gradually build up and decrease speed rather than stopping/starting instantly, though their max speed is still slow enough for a player to outrun them generally. Rolling Giants are also much more sensitive as to whether they are being looked at or not compared to other player-sight based enemies, meaning they react when they are at the edges of the screen. "Reverse-Coilheads" move when looked at or when they don't have line-of-sight of a player, and stop when they have line-of-sight of a player but no players are looking at them. "Fake-Coilheads" seemingly stop when looked at, but then may chase for a random amount of time before stopping again for a random amount of time. Rolling Giants each will pick one of the AIs randomly when they spawn in. Whilst Coilheads and Reverse-Coilheads are easy to discern by testing with the camera, Fake-Coilheads are a bit trickier and require more time of observing the Rolling Giant.
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Can set off Landmines, Boombas and Big Berthas
> * Only uses the Coilhead, ReverseCoilhead and RandomlyMoveWhenLooking AI types
* Strategy/Summary: The first step with a Rolling Giant is to identify it's AI type. They are relatively fast when roaming around and have excellent vision in all directions, so it is best to be prepared to sprint away. If the Rolling Giant chases whilst being looked at, it is either a Reverse-Coilhead or Fake-Coilhead. If it stops, it is either a Coilhead or Fake-Coilhead. From that point, the player should assume it is a Coilhead / Reverse-Coilhead respectively, but always be on guard in case it turns out to be a Fake-Coilhead, which can be figured out by the Rolling Giant randomly breaking from its expected behaviour. Coilhead Rolling Giants are relatively easy to trap much in the same way as Coilheads, whilst Reverse-ones are much harder as looking at them even a tiny bit in a tight space can result in instant death, though it is still possible. Fake-Coilhead ones are almost impossible to trap properly, as their unpredictable movement makes them tricky to bait into an area and contain. Normal Coilhead Rolling Giants are generally the safest ones, as they are easy to prevent from attacking and are slow at moving as they don't get a chance to buildup speed. Reverse-Coilhead Rolling Giants are much deadlier as they will follow closely behind players as they always want to be in line-of-sight of players they follow, making it very easy to look at them and cause them to charge. They can also be made to charge by _other_ players looking at them, making them even deadlier in uncoordinated teams. Fake-Coilhead Rolling Giants are mostly deadly in terms of their trickery. In terms of avoiding them, it is completely random if they decide to behave and stay still when looked at or charge, making it hard to determine how dangerous they are compared to the other two.

</details>

<details>

<summary>Butler</summary>

* Name(s): Butler
* Mod: Vanilla
* Appearance: A large round humanoid creature, with small tuffs of hair and beady eyes, wearing a large black suit and welding a broom, brandishing a knife and grimace on it's face when angered. It plays a menacing hum noise when nearby, which changes to frantic horror music when angered.

<img width="516" alt="image" src="https://github.com/user-attachments/assets/475be23d-a382-402f-b51b-de17b2676bf9" />

* Power Level: 2
* Spawn Cap: 7
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Health: 8 (2 in Singleplayer), dies instantly to Shotguns or Knives
* Body Value: 35 (Knife)
* Damage: 10 (Rapidly)
* Behaviour: Roams around the interior, looking for players and sweeping it's broom. Upon finding one or more, it will then follow the nearest player loosely nearby, stalking them whilst sweeping. Brushing up against the Butler may result in it sneakily stabbing the player, whilst remaining passive. If the player it is stalking is alone for 12s, it will enter it's aggro state, where it will chase the player and attempt to rapidly stab them. If the player is able to escape for a while and then group up with other players again, the Butler will return to stalking. Upon killing a player whilst alone, the Butler will attempt to clean up the blood and cover up the scene. If the Butler is ever attacked by a player, or if the Butler is caught being aggressive by other players, it will remain aggro'd and just try to kill all nearby players. On death, it swells up and pops, pushing all nearby players back and spawning Butler Bees in it's place, whilst also dropping it's knife.
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Bees spawned by the Butler can be trapped behind doors, making it less annoying
> * Butler knives can be used to kill Coil-heads or disable turrets, adding merit to killing Butlers
> * Silly sound effect replacements (Clientside)
* Strategy/Summary: If playing in a large enough group where you don't need to split up often, such as early-game, the Butler can often be safely ignored and played around by just not being alone near it for too long. However, as players often get killed or split up to loot interiors more efficiently, particularly later-game, the Butler becomes more of a problem, so it's often a good idea to just kill it to prevent issues. The Butler can be killed fairly easily with a shovel solo, by just backing up, sprinting and jumping around it in circles whilst smacking it, doing your best to not let him stab you. It is also wise to choose a more open room to fight the Butler in, so there is plenty of space to strafe around it, as well as choosing a room where the Butler Bees it will spawn on death are easy to trap in. Care must be taken when it pops so it doesn't launch players into more harm or to take fall damage. The bees spawned once it is killed then need to be avoided or shut behind a door to keep them sealed away. Butlers can also be instakilled via Knives or Shotgun blasts, which makes killing multiple Butlers easier. If a Butler is ever encountered when solo, a split second decision must be made as to whether kill it or run away before it aggros.

</details>

<details>

<summary>Maid</summary>

* Name(s): Maid, Sakuya, Butler
* Mod: ScarletDevilMansion
* Appearance: A quiet, faceless "doll" dressed up like a maid, seen cleaning surfaces with a cloth, with an appearance matching that of Sakuya Izayoi from the Touhou series, wearing a blue and white dress.

<img width="516" alt="image" src="https://github.com/user-attachments/assets/b7671b90-ca1e-4d53-a56d-374e42c59039" />

* Power Level: 2
* Spawn Cap: 7
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Health: 6
* Body Value: 
* Damage: 50
* Behaviour: Identical to a Butler, except she can also chase players outside sometimes, and instead spawns a Ghost Knight on death rather than Butler Bees.
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Knives can be used to kill Coil-heads or disable turrets, adding value to killing Maids
> * Can escape outside to chase players (Unintended bug from StarlancerEnemyEscape)
* Strategy/Summary: The strategy for dealing with them is largely the same as the Butler, with the main difference being the Maid deals signifiacntly more damage, meaning players fighting it need to be confident at fighting Butlers and know how to strafe around it properly. On death, the Ghost Knight that is spawned deals much higher damage than the Butler Bees (almost insta-killing players on full), but then disappears for good, making it potentially less oppressive than Bees, meaning it might be worth sacrificing a player down to critical to then have no further issues. Because of this, less care needs to be taken as to _where_ the Maid is killed, as the resulting Ghost Knight doesn't need to be sealed away somewhere. Due to the Maid + Ghost Knight's lethality, fighting one when playing completely solo is ill-advised.

</details>

<details>

<summary>Ghost Knight</summary>

* Name(s): Ghost Knight, Red Knight, Fake Knight
* Mod: ScarletDevilMansion
* Appearance: A red semi-transparent variant of the Knight, which is a grey bulky cartoony knight statue.

<img width="516" alt="image" src="https://github.com/user-attachments/assets/cf66591f-f8e6-4664-91f2-377fcc6fe4bf" />

* Power Level: 0
* Spawn Cap: 5
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Health: Invincible, disappears after 1 attack
* Body Value: N/A
* Damage: 94
* Behaviour: Only spawns from SDM paintings and when a Maid is killed. Mostly behaves like a Knight (Coilhead), except it still slowly moves towards players whilst being watched rather than stopping completely. Upon hitting a player, it damages them once an then dissapears fully.
* Most Common Moon(s):
* Modpack Changes: 
> * Can only spawn from Gifts, SDM Paintings or when a Maid is killed
* Strategy/Summary: Due to their high damage, they can very easily finish off an already hurt player. Like Coilheads and other similar enemies, they should be watched to keep them from reaching people, but you must be careful as they will still slowly move towards you. If it is too much hassle, you could let them hit you just to get rid of it, though it will deal heavy damage and leave you vulnerable for the rest of the moon visit. As they only spawn from player actions like stealing paintings or killing Maids, they aren't a threat you need to actively look out for.

</details>

<details>

<summary>Masked</summary>

* Name(s): Masked, Mimic, Zombie, Fake Player
* Mod: Vanilla
* Appearance: Identical to that of a player, including whatever cosmetics they may have. Has a chance to be holding an item.
* Power Level: 1
* Spawn Cap: 10
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: Starting at 1x at 0 alive, gradually increasing up to 2.8x up to 7 being alive, then dropping to 1x between 7-10 being alive.
* Health: 4
* Body Value: 80% Chance to spawn with an item, of which it is a 50-50 between it being a Store Item or Random Scrap from that moon. 25% chance to drop said item on death.
* Damage: Instakill once grab attack is complete
* Behaviour: Masked roam around randomly, sometimes going in/out of entrances or even going back to the ship, until they stumble across a player. Upon doing so, they usually stop and stare at them for a few seconds, before approaching them, randomly alternating between running towards them and just walking. Upon touching a player, they enter a grab animation where they roar and puke blood onto them. If the animation finishes without being interrupted by them taking damage, the grabbed player is killed and turned into a Masked. Masked that manage to sneak back to the ship can sometimes be seen hiding behind furniture. They mimic the appearance of a random player in the lobby, including their models / cosmetics. If they attempt to mimic player voices, they will only mimic the voice of the player they are visually mimicking.
* Most Common Moon(s):
* Modpack Changes:
> * Copies player skins, including Model Replacements
> * Can mimic player voices, will do so much more than other similar enemies, and will only mimic the voice of the player's skin it is using
> * 80% Chance to spawn holding items, which have a 25% chance to be dropped
> * No longer has the arms-out zombie animation
> * Can spawn on all moons
> * Can showup on the monitor as holding an item, and no longer spin on the monitor
> * Paths better, particularly when hiding in the ship, or when using exits
> * Can set off Landmines / Boombas / Big Berthas
> * Is targeted and killed by Turrets
* Strategy/Summary: Mimics should always be killed as soon as possible, as they can spot players from far away and track them over incredibly long distances. Even if they never spot a player, they have a habit of finding their way to exits and back to the Ship. Mimics can be killed fairly easily with a shovel by smacking them and sprinting back to prevent the mimic from running up and grabbing them. Mimics can be broken out of the kill animation on another player by being struck with a shovel or even fists, making the enemy very trivial to deal with so long as 2 people are present and 1 has a lethal melee weapon, as the mimic will be unable to secure the kill. If nobody has a melee weapon, mimics can still be stunned with fists to prevent them grabbing a player, though they will still give chase. Turrets and Landmines will also kill mimics. However, if the mimics begin amassing in numbers and killing players, stunning them to prevent them grabbing players becomes much more difficult, and instead the best option would be to just run away.

</details>

<details>

<summary>Shy Guy (SCP 96)</summary>

* Name(s): Shy Guy, SCP 096, 096
* Mod: Scopophobia
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/374303d6-ac2f-4f96-8c11-3e4ccdbe41aa" />

<br>

<img width="516" alt="image" src="https://github.com/user-attachments/assets/4bc2b316-134f-4cdc-86c8-99a8f0c54bba" />

* Power Level: 1? 3?
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day?
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: N/A
* Damage: Instakill
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Can set off Landmines, Boombas and Big Berthas
> * Chases players that spot it almost immediately after being seen
> * It's spawn curve patched so it can spawn more easily
> * It's power level reduced so it can spawn more easily and because it is not a very oppressive enemy
> * Has the grace period for looking at it reduced from half a second to a third of a second
* Strategy/Summary: 

</details>

<details>

<summary>Harp Ghost</summary>

* Name(s): Harp Ghost, Harp, Ghost
* Mod: Haunted Harpist
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/33cddeb8-175b-4c1d-92c4-dc20072ff5e1" />

* Power Level: 1
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: Starting at 1x at the start of the day, gradually decreasing down to 0.7x by 2/5 of the day, then dipping to 0.3x by 2/3 of the day, then decreasing to 0x by the end of the day.
* Group Spawn Curve: 1x between 0-1 being alive, then gradually decreasing down to 0.7x as up to 3 are alive, then down to 0.5x
* Health: 4
* Body Value: 
* Damage: 45
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * It's rage mode speed is slightly reduced
> * The Harp volume is reduced slightly
> * The Harp value is massively reduced down to 70-150 from 150-300
* Strategy/Summary: 

</details>

<details>

<summary>Manor Lord</summary>

* Name(s): Manor Lord, Puppeteer
* Mod: CodeRebirth
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/4111c6a6-9033-4ef5-8e46-ea16c47c9648" />

* Power Level: 3
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: Starting at 0.8x at the start of the day, increasing to 1x by 1/3 of the day up to halfway through the day, then falling off to 0x by the end of the day
* Group Spawn Curve: N/A
* Health: 10, with an i-frame mechanic and invincibility prior to being aggro'd
* Body Value: 70-80 "Enemy remains" dropped when in last phase, another 70-80 when killed fully, Any spawned puppets turn into a Scrap, Needle is 32-64
* Damage: 25 (When hitting a Puppet)
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * It's power level is increased (Specifics?)
> * It's spawn cap is reduced (Specifics?)
* Strategy/Summary: 

</details>

<details>

<summary>Rabbit Magician</summary>

* Name(s): ?
* Mod: CodeRebirth
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/49c900d8-2f27-4ca3-994a-438d28a94c2b" />

* Power Level: ?
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: ?
* Group Spawn Curve: N/A
* Health: ?
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * ?
* Strategy/Summary: 

</details>

</details>

<details>

<summary>Cabinet</summary>

* Name(s): ?
* Mod: CodeRebirth
* Appearance: 

<img width="256" alt="image" src="https://github.com/user-attachments/assets/51b35a39-01c7-4ace-9853-e57bc4ccbdbb" />

<br>
<br>

<img width="256" alt="image" src="https://github.com/user-attachments/assets/2e7ed189-4958-4964-81b4-37744b969d97" />

* Power Level: ?
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: ?
* Group Spawn Curve: N/A
* Health: 8
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * ?
* Strategy/Summary: 

</details>

## High-Threat Enemies

<details>

<summary>Bracken</summary>

* Name(s): Bracken, Flowerman
* Mod: Vanilla
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/27f52c0a-d877-4152-b6a4-9ca3051a0d1d" />

* Power Level: 3
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: Starting at 0.45x at the start of the day, gradually increasing to 1x by 2/5 of the day and remaining there
* Group Spawn Curve: N/A
* Health: 5
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Random damage such as stray bullets from Nutcrackers will no longer insta-aggro the Bracken
> * Drops a body on death
* Strategy/Summary: 

</details>

<details>

<summary>Barber</summary>

* Name(s): Barber, Clay Surgeon, Invisible Man, Scissor Guy
* Mod: Vanilla
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/513ed187-8355-4f24-917f-904980d5614f" />

* Power Level: 1
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: Starting at 1x at the start of the day, gradually decreasing to 0x by the end of the day
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can set off Landmines, Boombas and Big Berthas
> * Multiple Barbers now function properly
> * Can now open doors properly, and their drumroll is no longer desynced from their movement
* Strategy/Summary: 

</details>

<details>

<summary>Maneater</summary>

* Name(s): Maneater, Baby
* Mod: Vanilla
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/46732765-7ec6-4c41-af79-bbe7c35b3ffd" />

<br>

<img width="516" alt="image" src="https://github.com/user-attachments/assets/aa02994b-dff1-4e2a-bb3a-46b3e8cd44fc" />

* Power Level: 2
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Health: 
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Can set off Big Berthas
> * Have their HP normalised to be 5 shovel hits or 1-2 shotguns blasts depending on range, instead of 12 hits regardless of damage source, making most damage sources more viable but the Knife less viable
> * Spawn with random little cosmetics, and say "Yippee"
> * Drops a body on death
* Strategy/Summary: 

</details>

<details>

<summary>Nutcracker</summary>

* Name(s): Nutcracker
* Mod: Vanilla
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/94c2dd79-845a-4852-bab5-cecfef2a5779" />

* Power Level: 1
* Spawn Cap: 10
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: 1x at 0 being alive, decreasing slightly to 0.88x at 1 being alive, increasing up to 1.7x at up to between 5-8 being alive, then decreasing down to 1x at 8-10 being alive.
* Health: 5, but invincible whilst the eye is covered
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Drops a body on death
> * Can set off Boombas / Big Berthas
* Strategy/Summary: 

</details>

<details>

<summary>Jester</summary>

* Name(s): Jester, Jack in a Box
* Mod: Vanilla
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/d1ea16c3-c476-4d23-93c5-2c1afa7e8d97" />

* Power Level: 3
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: 0.8x at the start of the day, gradually increasing up to 1x by the end of the day
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: Instakill
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * The animation for the hand cranking speeds up as it gets closer to popping (No effect on winding speed)
> * Can set off Landmines / Boombas / Big Berthas
* Strategy/Summary: 

</details>

<details>

<summary>Ghost Girl</summary>

* Name(s): Ghost Girl, Girl, Dress Girl
* Mod: Vanilla
* Appearance: 
* Power Level: 2
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Health: Invincible, even to Earth Leviathans
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Once spawned on any moon that isn't classed as "Haunted", Hauntings will begin to happen, such as the ship doors malfunctioning, lights flickering, signal translator messages appearing etc.
* Strategy/Summary: 

</details>

<details>

<summary>Country Roads Creature</summary>

* Name(s): Country Roads Creature, Skinny Man, Daddy Long Legs, The Creature
* Mod: CountryRoadCreature
* Appearance: 

<img width="512" alt="image" src="https://github.com/user-attachments/assets/9e4fe349-e812-463c-a97b-34af69732f9d" />

* Power Level: 3
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: Instakill after the grab animation
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Can set off Landmines / Boombas / Big Berthas
> * Max speed multiplier increased from x2.4 --> 3x
* Strategy/Summary: 

</details>

<details>

<summary>Duck</summary>

* Name(s): Duck
* Mod: CodeRebirth
* Appearance: 
* Power Level: 2
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: Starting at 0.7x at the start of the day, increasing up to 1x by 2/5 of the day, gradually decreasing down to 0.84x by the end of the day
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: Instakill if the task is failed
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Decreased power level
* Strategy/Summary: 

</details>

<details>

<summary>Ethereal Enforcer</summary>

* Name(s): Ethereal Enforcer, Enforcer Ghost, Green Ghost, Shield Ghost, Shotgun Ghost, Bodyguard Ghost
* Mod: Haunted Harpist
* Appearance: 

<img width="512" alt="image" src="https://github.com/user-attachments/assets/f8a56d7f-0293-4f49-b82f-21b5233b878e" />

* Power Level: 2.5
* Spawn Cap: 3
* Spawn No.: 3
* Time Spawn Curve: 0x at the start of the day, gradually increasing up to 0.3x by 3/4 of the day, shooting up to 1x by the end of the day
* Group Spawn Curve: N/A
* Health: 3 + a shield with 1 hit that regenerates every 25s
* Body Value: 50 value Shotgun, no extra shells
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Increased turn speed as it was too slow
> * Decreased health from 6 to 3
* Strategy/Summary: 

</details>

<details>

<summary>Puppet</summary>

* Name(s): Puppet, Doll, Mannequin
* Mod: CodeRebirth
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/080f2677-e99f-487d-bbd1-39ac90df407e" />

* Power Level: N/A
* Spawn Cap: N/A
* Spawn No.: 1
* Time Spawn Curve: N/A
* Group Spawn Curve: N/A
* Health: N/A
* Body Value: 32-64 Puppet Scrap spawned when Manor Lord is killed
* Damage: 25 to it's attached player upon touching any enemy (even harmless ones), instakill if it receives instakill damage (Such as a Landmine explosion)
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes: N/A
* Strategy/Summary: 

</details>

<details>

<summary>Slenderman</summary>

* Name(s): Slenderman
* Mod: FacelessStalker
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/5a8dc0b8-be21-4a2f-b33d-7f0a8742aaee" />

* Power Level: 1
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: N/A
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: Instakill
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Only spawns from pages being taken
> * It finds a place to stalk players from faster
> * It stalks players for only half as long before it starts chasing
> * It chases players for only half as long before disappearing
> * The chance for it to play a noise when it finds a stalking spot as well as when it starts approaching a player is increased to 100%
* Strategy/Summary: 

</details>

</details>

<details>

<summary>Mistress</summary>

* Name(s): Mistress, Ghost Lady, Lady in Blue
* Mod: CodeRebirth
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/4e4c65f7-05bc-4c92-917e-0b2611894c4b" />

* Power Level: ?
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: ?
* Group Spawn Curve: N/A
* Health: ?
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Has a 2x spawn multiplier during Snowfall, Blizzard, Eclipsed, Blackout and Solar Flare
> * Has a 3x spawn multiplier during Foggy
* Strategy/Summary: 

</details>

<details>

<summary>Dark Springman</summary>

* Name(s): ?
* Mod: CodeRebirth
* Appearance: 
* Power Level: ?
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: ?
* Group Spawn Curve: N/A
* Health: ?
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * ?
* Strategy/Summary: 

</details>

<details>

<summary>Red Pill</summary>

* Name(s): ?
* Mod: CodeRebirth
* Appearance: 
* Power Level: ?
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: ?
* Group Spawn Curve: N/A
* Health: ?
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * ?
* Strategy/Summary: 

</details>

# Outside Enemies

## Low-Threat Enemies

<details>

<summary>Manticoil</summary>

* Name(s): Manticoil, Bird
* Mod: Vanilla
* Appearance: 

![ManticoilFlee](https://github.com/user-attachments/assets/c5c75a8d-6820-4c38-a8f9-92b1dcad6f44)

* Power Level: 1
* Spawn Cap: 16
* Spawn No.: 1
* Time Spawn Curve: (Daytime) 1x at the start of the day, rising to 1.1x by 1/3 of the day, then rapidly decreasing to 0x by the end of the day
* Group Spawn Curve: N/A
* Health: 2
* Body Value: 
* Damage: N/A, but has a 2% chance to spawn with a turret on it's head
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Drops a body on death
> * Can setoff Landmines / Boombas / Big Berthas should it ever find itself in the presence of one
> * Is targeted and killed by Turrets
* Strategy/Summary: 

</details>

<details>

<summary>Roaming Locust</summary>

* Name(s): Roaming Locust, Bugs
* Mod: Vanilla
* Appearance: 
* Power Level: 1
* Spawn Cap: 5
* Spawn No.: 1
* Time Spawn Curve: (Daytime) 0.5x at the start of the day, rising to 1x by the middle of the day, then cutting off
* Group Spawn Curve: N/A
* Health: 
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes: N/A
* Strategy/Summary: 

</details>

<details>

<summary>Tulip Snake</summary>

* Name(s): Tulip Snake
* Mod: Vanilla
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/c812fc4c-70c6-4a9d-abee-b5f75f5067b0" />

* Power Level: 0.5
* Spawn Cap: 12
* Spawn No.: 4
* Time Spawn Curve: (Daytime) 0.5x at the start of the day, rising to 0.85x by 1/3 of the day, then gradually increasing to 1x by the end of the day 
* Group Spawn Curve: N/A
* Health: 1, 1% chance to be instakilled by a LethalHands punch
* Body Value: 
* Damage: N/A, though dropping players can cause fall damage, as well as jetpack damage when ramming into a wall quickly
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Drops a body on death
> * Can setoff Landmines / Boombas / Big Berthas should it ever find itself in the presence of one
> * Is targeted and killed by Turrets
> * Has a 1% chance to die to LethalHands punches
* Strategy/Summary: 

</details>

<details>

<summary>Horseshoot Crab</summary>

* Name(s): Horseshoot Crab, Horseshoot, Horseshoe Crab, Horse
* Mod: Surfaced
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/1256a3a4-fa9b-4043-ac05-5a00b587e415" />

* Power Level: 0.1
* Spawn Cap: 3
* Spawn No.: 5
* Time Spawn Curve: (Daytime) 1x at the start of the day, gradually decreasing down to 0.5x by the end of the day
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: N/A, but the launch can deal fall damage
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes: N/A
* Strategy/Summary: 

</details>

<details>

<summary>Peepers</summary>

* Name(s): Peepers, Starfish, Eyes
* Mod: Peepers
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/ef9199b0-60d3-4c60-bda9-9814aef7375d" />

* Power Level: 0
* Spawn Cap: N/A
* Spawn No.: 4
* Time Spawn Curve: N/A, uses custom spawning logic, presumably a high spawn chance at the start of the day that drops off
* Group Spawn Curve: N/A
* Health: 1, also dies to stuns like Stun Grenades and Radar Boosters, as well as Laser Pointers
* Body Value: 
* Damage: None, but slows the player down
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Drops a body on death
> * Since it can be spectated and spoken through, it can act as a way for dead players to reliably communicate with alive ones
> * Can setoff Landmines / Boombas / Big Berthas should it ever find itself in the presence of one
> * Is targeted and killed by Turrets
* Strategy/Summary: 

</details>

<details>

<summary>Boom Bird</summary>

* Name(s): Boom Bird, Mic Birds
* Mod: Biodiversity
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/a0f0b8c3-895b-4ecb-a34e-19aefb0fc69f" />

* Power Level: 1
* Spawn Cap: N/A
* Spawn No.: 1
* Time Spawn Curve: (Daytime) 1x in the first 1/4 of the day, gradually decreasing to 0x by the end of the day
* Group Spawn Curve: N/A, but overtime they duplicate and spawn more, with a very high cap
* Health: 3 hits, regardless of the damage source
* Body Value: 
* Damage: N/A
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can setoff Landmines / Boombas / Big Berthas should it ever find itself in the presence of one
> * Is targeted and killed by Turrets
* Strategy/Summary: 

</details>

<details>

<summary>Nemo</summary>

* Name(s): Nemo, Fish, Clownhorn Fish
* Mod: Surfaced
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/357ad66d-9752-47b3-af5a-6b56e554efc0" />

* Power Level: 1
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: (Daytime, though can also be found inside too) 1x at the start of the day, decreasing down to 0x by the end of the day
* Group Spawn Curve: Starting at 1x when 0 are alive, gradually decreasing down to 0x by 10 being alive
* Health: 4, Explodes when squeezed
* Body Value: 
* Damage: 0, though can inflict debuffs at random and triggers an explosion on death similar to that of an easter egg which deals damage
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Drops a body on death
> * Has its HP doubled to prevent accidental kills with a shovel
> * Has its spawn cap increased to 2
> * Is made much much rarer than normal
> * Mostly spawns daytime outside on moons rather than inside
> * Since it can be spectated and spoken through, it can act as a way for dead players to reliably communicate with alive ones
* Strategy/Summary: 

</details>

<details>

<summary>Urchin</summary>

* Name(s): Urchin
* Mod: Surfaced
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/ed939edf-8545-4048-a10c-5ddfcdf2ee12" />

* Power Level: 0
* Spawn Cap: 4, but often exceeds it
* Spawn No.: 1
* Time Spawn Curve: (Daytime) 1x at the start of the day, gradually decreasing to 0x by the end of the day
* Group Spawn Curve: N/A
* Health: 3, though big ones split into 2 more
* Body Value: N/A
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Will path to and can Enter/Leave the Facility at random intervals
> * Can setoff Landmines / Boombas / Big Berthas
> * Is targeted and killed by Turrets
* Strategy/Summary: 

</details>

<details>

<summary>Redwood Titan</summary>

* Name(s): Redwood Titan, Redwood Giant, Red Giant, Redwood
* Mod: CodeRebirth
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/996773cd-8783-41ab-a500-a5cfc17e6ce1" />

* Power Level: 3
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: 0.3x at the start of the day, mostly increasing up to 1x halfway through the day, then gradually falling off to 0.8x by the end of the day
* Group Spawn Curve: N/A
* Health: 69
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Drops a body on death
> * Can setoff Landmines / Boombas / Big Berthas should it ever find itself in the presence of one
> * Is targeted and killed by Turrets
> * Spawn cap increased from 1 to 2
> * Will not spawn during Tornado or Meteor Shower
* Strategy/Summary: 

</details>

<details>

<summary>Guardsman</summary>

* Name(s): ?
* Mod: CodeRebirth
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/81c26a69-678f-4e4c-a27c-61508d238995" />

* Power Level: ?
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: ?
* Group Spawn Curve: N/A
* Health: ?
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Will not spawn during a Solar Flare
* Strategy/Summary: 

</details>

<details>

<summary>Cutiefly</summary>

* Name(s): ?
* Mod: CodeRebirth
* Appearance: 

<img width="256" alt="image" src="https://github.com/user-attachments/assets/1b60c088-f82b-4721-944d-5e760e87da75" />

* Power Level: ?
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: ?
* Group Spawn Curve: N/A
* Health: ?
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * ?
* Strategy/Summary: 

</details>

<details>

<summary>Cactus Giant</summary>

* Name(s): ?
* Mod: CodeRebirth
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/605c9bb5-4ffc-410b-9ad4-e84b2be1c6c8" />

* Power Level: ?
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: ?
* Group Spawn Curve: N/A
* Health: ?
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Has a 2x spawn multiplier during Heatwave
* Strategy/Summary: 

</details>

## Medium-Threat Enemies

<details>

<summary>Circuit Bees</summary>

* Name(s): Circuit Bees, Red Locust Bees, Bees
* Mod: Vanilla
* Appearance: 
* Power Level: 1
* Spawn Cap: 6
* Spawn No.: 1
* Time Spawn Curve: 1x for the first 1/10 of the day, then instantly shoots down to 0x for the rest of the day
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
* Strategy/Summary: 

</details>

<details>

<summary>Baboon Hawk</summary>

* Name(s): Baboon Hawk
* Mod: Vanilla
* Appearance: 

<img width="512" alt="image" src="https://github.com/user-attachments/assets/c938ab9f-05ef-4daa-9e51-99c2632ba901" />

* Power Level: 0.5
* Spawn Cap: 15
* Spawn No.: 2
* Time Spawn Curve: (Outside) Consistent across the day
* Group Spawn Curve: 1x at 0 being alive, increasing to 2x when 1 is alive, then 2.3x when 2 are alive, then gradually falling off to 1x at 4 being alive, then falling off further to 0.21x by up to 10 being alive.
* Health: 4
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Drops a body on death
> * Can Enter/Leave the Facility at random intervals, resulting in them looting parts of the facility and bringing items back to their nest
> * Can setoff Landmines / Boombas / Big Berthas
> * Is targeted and killed by Turrets
> * Their nests are patched to spawn in better without being blocked
* Strategy/Summary: 

</details>

<details>

<summary>Earth Leviathan</summary>

* Name(s): Earth Leviathan, Worm
* Mod: Vanilla
* Appearance: 

![LeviathanFrameSize2](https://github.com/user-attachments/assets/b4a8fc8a-d927-4184-8a40-d95ec5f37eb9)

* Power Level: 2
* Spawn Cap: 3
* Spawn No.: 1
* Time Spawn Curve: (Outside) Consistent across the day
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
* Strategy/Summary: 

</details>

<details>

<summary>Ogopogo</summary>

* Name(s): Ogopogo, Nessie, Sea Worm, Lake Monster, Loch Ness
* Mod: Biodiversity
* Appearance: 
* Power Level: 2
* Spawn Cap: 1, though varies between moons
* Spawn No.: 1
* Time Spawn Curve: (Outside) 1x at the start of the day, gradually falling off to 0x by the end of the day
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: Technically none, but normally kills players via fall damage (instakill usually) or drowning
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * It's lose range is extended slightly, meaning players need to get a bit further away for it to forget them
> * Makes ambient noise inside the Mineshaft much more often
> * Can spawn more than once on the same moon
> * Removed from Gorgonzola due to being too oppressive at the Main Entrance
* Strategy/Summary: 

</details>

<details>

<summary>Vermin</summary>

* Name(s): Vermin, Sea Leaches
* Mod: Biodiversity
* Appearance: 
* Power Level: 0
* Spawn Cap: 8
* Spawn No.: 1, though several are spawned by Ogopogo following an attack
* Time Spawn Curve: N/A
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Don't spawn naturally, only from when Ogopogo pulls someone into the water
* Strategy/Summary: 

</details>

<details>

<summary>Bruce</summary>

* Name(s): Bruce, Shark
* Mod: Surfaced
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/af91ea81-f66a-4170-b642-abff51cbd103" />

* Power Level: 3
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: (Outside) 0.2x at the start of the day, peaking at 1x halfway through the day, then falling off slightly to 0.8x by the end of the day
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: Instakill
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can setoff Landmines / Boombas / Big Berthas should it ever find itself in the presence of one
> * Range for chasing players at 80 HP or below is massively reduced, with the 50 HP and 20 HP range being reduced slightly as well
* Strategy/Summary: 

</details>

<details>

<summary>Driftwood Giant</summary>

* Name(s): Driftwood Giant, Driftwood, Orange Giant, Throwing Giant
* Mod: TheGiantSpecimens
* Appearance: 
* Power Level: 1
* Spawn Cap: 4
* Spawn No.: 1
* Time Spawn Curve: (Outside) 1x from the start of the day until 4/5 of the day, then shooting down to 0x for the last 1/5 of the day
* Group Spawn Curve: 1x at 0 being alive, gradually decreasing down to 0x at 10 being alive
* Health: 30
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can setoff Landmines / Boombas / Big Berthas should it ever find itself in the presence of one
> * Is targeted and killed by Turrets
> * Scream range is reduced slightly
* Strategy/Summary: 

</details>

<details>

<summary>Giant Sapsucker</summary>

* Name(s): ?
* Mod: CodeRebirth
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/770d5954-2803-439b-96a0-800cdc809239" />

<br>

<img width="516" alt="image" src="https://github.com/user-attachments/assets/0efa4677-760a-42e5-a032-1afdc9ea9c5a" />

* Power Level: ?
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: ?
* Group Spawn Curve: N/A
* Health: ?
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * ?
* Strategy/Summary: 

</details>

<details>

<summary>Kidnapper Fox</summary>

* Name(s): ?
* Mod: CodeRebirth
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/f9a89a9f-0927-43e0-b081-e3e22304579f" />

* Power Level: ?
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: ?
* Group Spawn Curve: N/A
* Health: ?
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * ?
* Strategy/Summary: 

</details>

## High-Threat Enemies

<details>

<summary>Eyeless Dog</summary>

* Name(s): Eyeless Dog, Dog, Blind Dog, Mouth Dog
* Mod: Vanilla
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/e440be53-83f5-4590-b1b7-9c7f15f7acd1" />

<br>
<br>

<img width="516" alt="image" src="https://github.com/user-attachments/assets/cb0dc94a-3e3d-4ac9-9290-42319adcc957" />

<br>

(Gorgonzola Cheese Variant)
* Power Level: 2
* Spawn Cap: 8
* Spawn No.: 1
* Time Spawn Curve: (Outside) Consistent across the day
* Group Spawn Curve: N/A
* Health: 12
* Body Value: 
* Damage: Instakill on players, 3 shovel hits to enemies
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
> * Drops a body on death
> * Can setoff Landmines / Boombas / Big Berthas should it ever find itself in the presence of one
> * Is targeted and killed by Turrets
> * Can now hear players using tech chat thanks to the text-to-speech
> * Can now hear players jumping, preventing sprint-jumping cheese
> * Very rarely spawns indoors on some moons
* Strategy/Summary: 

</details>

<details>

<summary>Forest Giant</summary>

* Name(s): Forest Giant, Forest Keeper, Giant
* Mod: Vanilla
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/2a124863-acc8-47c0-aa7d-8fd7ab60ccc6" />

* Power Level: 3
* Spawn Cap: 3
* Spawn No.: 1
* Time Spawn Curve: (Outside) Consistent across the day
* Group Spawn Curve: N/A
* Health: 38
* Body Value: 
* Damage: Instakill once grab animation is done
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Drops a body on death
> * Can setoff Landmines / Boombas / Big Berthas should it ever find itself in the presence of one
> * Is targeted and killed by Turrets
> * It's AI is patched, so it correctly loses aggro on a player after they remain out of sight rather than aggro'ing instantly
> * Will use a different texture on Snowy moons
> * Forest Giants are preyed on by Redwood Titans, which also boost the spawn rates of Forest Giants when one is alive
* Strategy/Summary: 

</details>

<details>

<summary>Old Bird</summary>

* Name(s): Old Bird, Robot, Giant Robot
* Mod: Vanilla
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/45a4744f-f0d0-441f-9b0b-3d31210d9535" />

* Power Level: 3
* Spawn Cap: 20
* Spawn No.: 1
* Time Spawn Curve: 0.23x at the start of the day, gradually increasing to 1.18x by the end of the day. Note that this is the chance for one to "spawn" by replacing an "asleep" Old Bird with an "Awake" one. Because of this, the Old Birds are already "spawned" onto the map at the start of the day.
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can setoff Landmines / Boombas / Big Berthas should it ever find itself in the presence of one
> * Solar Flare weather will cause Old Birds to randomly malfunction, waking up earlier or being turned off periodically
> * Their rockets are seemingly more deadly than usual, able to instakill enemies or players on directs hits
* Strategy/Summary: 

</details>

<details>

<summary>Monarch</summary>

* Name(s): ?
* Mod: CodeRebirth
* Appearance: 

<img width="516" alt="image" src="https://github.com/user-attachments/assets/11561542-cf2f-4b14-9cc8-978915da9d8e" />

* Power Level: ?
* Spawn Cap: 2
* Spawn No.: 1
* Time Spawn Curve: ?
* Group Spawn Curve: N/A
* Health: ?
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Has a 10x spawn multiplier during Dust Clouds weather
> * Has a 2x spawn multiplier during Heatwave weather
> * Has a 1.5x spawn multiplier during Eclipsed weather
> * Has a 1x spawn multiplier during Clear weather, and a 0x spawn multiplier for all other weathers
* Strategy/Summary: 

</details>

# Removed Enemies
<details>

<summary>SCP 173</summary>

* Name(s): SCP 173, 173, Statue, Peanut
* Mod: SCP173
* Appearance: 
* Power Level: 4
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: x0.5 at the start of the day, increasing up to 1x by the end of the day
* Group Spawn Curve: N/A
* Health: Invincible
* Body Value: 
* Damage: Instakill
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Can mimic player voices
* Strategy/Summary: 

</details>

<details>

<summary>Stalker</summary>

* Name(s): Stalker, Men Stalker
* Mod: men stalker
* Appearance: 
* Power Level: 3
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: 2x at the start of the day, increasing to 3x by the end of the day
* Group Spawn Curve: 1x at 0 alive, falling off to 0x by 10 being alive
* Health: 5
* Body Value: 
* Damage: 
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
* Strategy/Summary: 

</details>

<details>

<summary>Oni</summary>

* Name(s): Oni, Masked, Buffed Mask, Red Mask, Samuari Masked, Seichi Masked
* Mod: Seichi
* Appearance: 
* Power Level: 1
* Spawn Cap: 8
* Spawn No.: 1
* Time Spawn Curve: Consistent across the day
* Group Spawn Curve: 1x when 0 are alive, increasing up to 2.8x up to 8 being alive, and then decreasing down to 1x again between 8-10 being alive
* Health: 5
* Body Value: 
* Damage: Instakill once grab animation is done
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Copies player skins, including Model Replacements
> * Can mimic player voices, will do so much more than other similar enemies, and will only mimic the voice of the player's skin it is using
> * Can spawn holding items, which have a 20% chance to be dropped
> * No longer has the arms-out zombie animation
> * Can spawn outside of Seichi in rare situations, such as from SDM paintings and Gifts
> * Can showup on the monitor as holding an item, and no longer spin on the monitor
> * Paths better, particularly when hiding in the ship, or when using exits
> * Can set off Landmines / Boombas / Big Berthas
> * Is targeted and killed by Turrets
* Strategy/Summary: 

</details>

<details>

<summary>Mario</summary>

* Name(s): Mario, Super Mario
* Mod:ReindogAndFriends
* Appearance: 
* Power Level: 2
* Spawn Cap: 1
* Spawn No.: 1
* Time Spawn Curve: 0.3x at the start of the day, increasing up to 0.7x by 7/10 of the day, decreasing to 0x by the end of the day
* Group Spawn Curve: N/A
* Health: 10
* Body Value: 
* Damage: 45
* Behaviour: 
* Most Common Moon(s):
* Modpack Changes:
> * Only drops 1 1-Up Mushroom instead of 1-3
> * Can set off Landmines / Boombas / Big Berthas
* Strategy/Summary: 

</details>