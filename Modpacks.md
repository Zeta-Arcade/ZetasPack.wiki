# Modpacks

Our modpack is split into separate versions, that take the main modpack and make some adjustments to it to alter the difficulty or focus of the gameplay.

***

## Main Packs
These are the main versions of the modpack, that play similarly to the main pack which itself plays similarly to vanilla, just adding more content and rebalancing some things.

### Testudination (Normal)
[![Testudination - Normal](https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-Testudination-1.0.2.png.128x128_q95.png)](https://thunderstore.io/c/lethal-company/p/ZetaArcade/Testudination/)

This modpack is the main one. All documentation on the wiki is in reference to this version of the modpack, and all the other versions of the modpack take this one and make changes to it. The balance and difficulty is fair, offering a slight challenge but still being reasonable to play for new players and offering plenty of depth for more experienced players.

<details>
  <summary><b>Old Changelog archive</b></summary>
  <br>

## 1.8.8
- Due to the issues with turrets firing through walls on the Drains, the following changes are being made:
> -Experimentation: Drains --> SubSystems <br>
> -Aquatis: Drains --> Nothing <br>
> -Adamance: Drains --> SubSystems <br>
> -Halation: Drains --> Storehouse <br>
> -Arcadia: Drains --> Nothing <br>
> -Hydro: Drains --> Nothing <br>
> -Mazon: Drains --> Nothing <br>
> -Sorrow: Drains --> Nothing <br>
> -Titan/Secret Labs: Drains --> Nothing <br>

- Added Cruiser Additions (Items in the cruiser are now automatically moved into the ship in orbit, and there is a few more buttons you can use in the Cruiser)

## 1.8.7
- Added new Poltergeist noises
- Config inside of PackCustoms to mute Espira ambience and the Momiji plush AWOO sound, enabled by default
- Nukes are now 3x as common during Military Occupation weather
- Fixed the scrap value of Momiji Nesobari, Kasane Teto, Kuroneko Chen Fumo, and Lost World Flandre Fumo
- Removed Wallets from Wooden Crates
- Increased default chance for a stinger to play from 2.5% --> 10%
- Increased the threshold for an interior to be considered "rare" to guarantee a stinger from 8% --> 20%

## 1.8.6
- Disabled "Bad Romance", "Everyone Can Fly" and "Bertha Lever" dice effects
- Removed the very low Jester weight from Oxyde
- Reduced Bioscan cost from 50 --> 5, but increased Bio Scan upgrade cost from 400 --> 1000. This makes the bioscan very cheap, but all it does is tell you how many "entities" are alive currently. The 1k upgrade then makes it list every enemy, much like the standard item scan.
- Enabled VitalsScan and Vitals Upgrade (Costs 50 to run, and 1500 to upgrade to be free)
- Lowered Collateral's max inside power from 8 --> 6 (Now the same as Assurance) to keep it's difficulty in check
- Removed Roaming Locusts from Espira (Since they also made noise to attract dogs, just like the Manticoils)
- Removed Rodriguez from Wooden Crates, probably fixed OxyBoost not appearing in Wooden Crates
- Muted the default Meltdown music manually, so it shouldn't play over the custom meltdown music
- Properly muted the ship "squeak" noises in orbit
- Added more main menu loading images!!
- Removed MouseSensitivityIncreaser
- Updated Whiteboard Text
- Added some new Game Over, Hands Full and Spawn messages
- Fixed some loading tips

## 1.8.5
- Updated StreamOverlays (Added my weather icons to the Twitch stream overlay)
- Updated ZetasPackCustomisations (New Poltergeist sounds, Silent's "Military Occupation" weather, removed some loading images, option to mute the ship squeaking sound for when LethalResonance is disabled)
- Added Silent's Military Occupation weather, which:
> -+10% scrap value
> -Injects Shotguns, Rocket Launchers and Dynamite into the moon
> -3x spawn rate for all weapon scraps
> -Peacekeepers are injected indoors
> -Old Birds are injected outdoors at a high weight, Peacekeepers are injected at a low weight
> -2x spawn rate for Lockers, Peacekeepers, Nutcrackers, Coilheads, Jimothys and Nancys
> -Only spawns after Eclipsed at a fairly high weight, and uses the same following weather chances as Eclipsed (Temporary change)
- Eclipsed and all other weathers that boost weapon spawn rates now boost the spawn rate of the Microwave Weapon
- Forsaken now multiplies page spawn rates by 6x instead of 1.5x
- Lowered Zort instrument volume from 1 --> 0.4
- Increased Maritopia interior size from 1.3 --> 3
- Re-enabled SuitsTerminal chat commands, allowing players to change their suits in the chat rather than needing the terminal
- Lowered OxyBoost price from 75 --> 30
- Disabled the random spin time on Dice
- Updated some Loading Tips

## 1.8.4
- Removed AlwaysInBounds, added NoVoidDeath (You should now correctly be teleported back to the ship if you end up out of bounds in interiors like the SDM, due to Teleporter Traps / Inverse)
- Lowered Elder spawn chance on Vow and March
- Dice no longer do the visual explosion (Reducing confusion, as well as preventing them from setting off Nukes so easily)
- Disabled Paparazzi and Blame Glitch dice effects
- Applied Urchins spawn cap from Lunar into all other packs
- Properly removed the Utility Belt from the store
- Fixed the Gray Apartments generation issues
- Fixed Pool Rooms having too high spawn rate on Halation, and PlayZone having too low a spawn rate
- Lowered Vehicle Hanger spawn weight on Halation, increased Studio spawn weight
- Added Studio to Collateral, Espira and Asteroid-13
- Added Slaughterhouse to Collateral 

## 1.8.3
- Updated ZetasLoadingMusic
- Lowered the general loading music volume from 0.5 --> 0.4
- Adjusted the following weather scrap values:
> -Stormy + Solar Flare +40% --> +50%
> -Blackout + Majora +0% --> +90%
> -Eclipsed + Majora +0% --> +100%
> -Heatwave + Majora +80% --> +90%
> -MajoraMoon + Earthquakes +85% --> +95%
> -Snowfall > Blizzard +35% --> +40%
- The Cabin interior is now injected during Snowfall and Blizzard weathers (And all variations)
- Cactus Giants now have a 2x spawn rate during Heatwave
- Fixed Aurora Borealis having a scrap amount multiplier
- Fixed Bees spawning when they shouldn't on Eclipsed+Flooded
- Fixed Tulip Snakes spawning then they shouldn't on Toxic Smog
- Fixed Forsaken having 2 CountryRoadsCreatures multipliers
- Lowered Urchin cap from 25 --> 15, and applied changes into Lunar
- Adjusted Espira's daytime spawn weights, and removed Ravencoils since they aggro the Dogs too often
- Removed BioDiversity fully from the pack rather than just disabling
- Removed PomPom model
- Updated some DiffozTweaks settings

## 1.8.2
- Updated ZetasMoonDiscounts
- Re-enabled Scopophobia (Shy guy), and lowered the value of ShyGuyPaintings from 120-180 --> 60-120
- Added LoadingMusic + ZetasLoadingMusic, removed LalalatteLoadstone
- Disabled Loadstone's loading music
- Elders, Creakers, Arachnoheads and Corpse Crawlers can now be spectated
- Increased Flaregun price from 100 --> 120, and increased ammo price from 30 --> 60
- Lowered Boombox price from 60 --> 30
- Lowered Gratar items from 28-32 --> 26-30
- Increased Mazon items from 26-31 --> 27-32
- Reduced Mazon max outside power from 10 --> 8
- Added Eyeless Dogs to Aquatis at a low weight, increased chance of Cactus Giant on Aquatis
- Removed the low Military Plane (Debt Collector) spawn chance on Embrion
- Office now has a +2 scrap bonus
- Increased Sub-Systems scrap bonus from +2 --> +4
- All combined weather that include Flooded or Stormy have had their scrap value increased
- Infestations are now disabled (Will be enabled in some pack variations) 

## 1.8.1
- Added another config alias for the Backrooms interior
- Fixed Offense's interior spawn weights
- Fixed Collateral's inside enemy curve
- Fixed Grey Apartments weight on Asteroid-13
- Made the Midnight Sanctuary slightly larger
- Changed the Discord rich presence text slightly
- Lowered value of rare cartridge drops from enemies
- Buffed Easter Egg chance to explode back up to 25%, reduced Rocket Launcher price back down from 600 --> 400, and reduced Missile price from 150 --> 100
- Removed Wallets from Reserved utility slot
- Phones are now unlocked by default (Should hopefully fix issues related to unlocks not persisting after reloading a save file)
- Phones now hangup when you put them away
- Increased Phone listening distance from 5 --> 15
- Reduced phone background sound volume from 1 --> 0.75
- Reduced phone voice volume from 0.8 --> 0.75
- Reduced phone Ringtone volume from 0.6 --> 0.4
- Increased phone static volume from 0.7 --> 0.85
- Increased Phone connection heal time from 45s --> 60s
- Increased Apparatus disruption range for phones from 100 --> 200
- Increased Radar booster signal boost range from 100 --> 200, and Switchboard boost range from 50 --> 100
- Elders are now invincible rather than just having 80 HP, making them like Classic Forest Giants
- Driftwoods no longer target Elders
- Increased the chance for the following enemies to drop a coin on death to 100%: Cactus Giant, Bell Crab, Enforcer Ghost, Harp Ghost, Thumper, Nutcracker, Butler, Masked, Eyeless Dog, Spider, Monarch
- Increased the chance for Lootbugs, Baboon Hawks and Snare fleas to drop a coin from 5% --> 25%
- Increased the chance for Tulip snakes to drop a coin from 5% --> 10%
- Default keybinds for CustomEmotesAPI, TooManyEmotes, Poltergeist and SpectateEnemies are now included in the modpack. If you have already changed those keybinds, this won't affect you, but for any new users this means the keybinds will play nicer with each other now
- Updated Cat Names
- Updated Readme Links
- Updated Loading Tips

## 1.8.0
### General
- Added CatLaser, ReservedJsonSlots, LethalPhones, TurretAlwaysLaser, JesterFearEffects, GoofyRingTones, Arabic Nokia Ringtone
- Added v70PoweredLights Fix, making some newer tiles from v70 onwards be able to be powered down by the Breaker Box
- Added AdRevenue, whereby random ads provide 5 credits (+1 for each player in the lobby)
- Added BrackenLootRoom, causing items to be able to spawn inside the "Bracken" / "Backrooms" tile in the facility
- Updated MonoDetour, Sanguine and Maritopia
- Updated ButteryFixes (Mostly QoL changes to the visuals on the body part scraps)
- Updated UpturnedVariety (Fancy Lamp variants now work)
- Updated SellBodiesFixed (Enemy body values are now fixed)
- Updated Surfaced (Mantis Shrimps are enabled again, Big Bertha bugs are *probably* fixed)
- Updated StorageComplex, now with a new visual overhaul
- Updated CodeRebirth, most notably featuring:

> -New coin system rework, including Vending Machines you can find on all moons to spend coins at, New "Dollar" and "Wallet" currency you can find, and a "debt" mechanic, whereby a debt collector will spawn and harass you if you steal from the shop, or if your money counter goes negative (such as dying when you have no coins left in the Denominator)

> -Beartraps now all enemies, briefly stunning them

> -Crate Mimics (still only on Desolation) now have visual tells

> -All crates can now be destroyed via fire/explosions/lightning. Killing Crate Mimics yields a reward

> -Cranes now drop when disabled, can be enabled again much faster, play a noise when they stop tracking someone and another when they are about to re-activate

> -Cranes have slightly better spawning, being less likely to spawn close to the ship or in ways where the laddy is innaccessible

> -All traps and crates now have radar icons

> -Cutieflys now dissapear later in the day

> -Buggy behaviour from Mistress, Monarch, Redwood Giant, Driftwood Giant and the Rabbit Magician are fixed

> -QoL changes to Puppet, Mistress and Monarch behaviour

> -New scraps and furniture

- Removed WesleysInteriors + WesleysInteriorsAddon, as a result from our server poll. 

> The main reason for this were high memory and very divisive interiors, with the only interior universally liked being the Toy Store, with every other one coming with major flaws regarding balance, loot distribution etc. Whilst this was outweighed with ScienceBird's interior scrap bonuses placed on bad interiors, it didn't compensate enough for people to enjoy playing them. Many other modded interiors, whilst lacking in visuals compared to wesleys, boasted better balance and design overall.

- Removed Derelict, added Collateral

> The moon just didn't vibe well. LunarConfig's buggyness with outside object spawns cucked my plans to make it a unique "crates indoors and a few traps outdoors" moon, flipping the objects around. Without this gimmick, it didnt have much going for it.

- Removed Bozoros, added Hydro

> Bozoros has always suffered with performance issues, especially as the pack has gotten larger and when trying to host bigger lobbies. Whilst visually it was nice, gameplay wise the layout was very boring, and the mechanics weren't very interesting.

- In terms of our own leaderboard system, "No Oxyde" will now mean no visiting Oxyde at all, not just "No selling on Oxyde", due to the new mechanics with the shop

### Traps and Enemies
- Disabled Beartraps due to balance issues
- Removed Toxic Barrels (Since Derelict is removed)
- ~~Halved beartrap spawns on Adamance and Aquatis~~
- Gifts no longer spawn traps
- Turrets now always have their light + "red dot" on, which makes them easier to spot in darker interiors and more open spaces, making them more fair to deal with, whilst also making it harder to discern if they are aggro'd onto you at a glance, especially when out of audible range
- Increased amount of time for entities to die to Quicksand
- Sapsuckers and Rolling Giants no longer die to Quicksand
- Ghost Dogs, Phantom Brackens and Polterbugs no longer die to Quicksand or Traps
- Ghost Dogs no longer die to the Ship door
- Added Elders (Invincible larger Forest Giant variants) to all pools with Forest Giants at an uncommon rate
- Increased Rabbit Magician power level from 1 --> 3
- Lowered Espira max outside power from 8 --> 3, and lowered the outside spawn curve
- Added low chance for Phantom Bracken to spawn outside on Espira
- Lowered Triplet power level from 2 --> 1
- Jimothy's have their spawn weight reduced by 90% on the Office Interior, since too many will spam the elevator
- Cabinets, Arachnoheads, Corpse Crawlers, Mannequins, and Ghost enemies from Espira now mimic voices
- Blue Lobsters no longer hurt you by touching a Manor Lord Puppet
- The Debt Collector can spawn naturally on Maritopia and Embrion
- Reduced spawn chance for the crashed ship (For unlocking Oxyde) to 10%, but made it 100% on Embrion
- Reduced chance for Microwave hell from 10% --> 5%
- Whenever a Jester winds, all players inside get the fear effect. When it begins chasing, the fear level increases further
- Lootbugs no longer leave/exit the facility as frequently

### Interiors
Added these new interiors, with the following scrap bonuses:
> -ACF: +4

> -Vehicle Hanger: +2

> -Foundry: +0

> -Raven Manor: +4

> -Cabin: +2

> -Sub Systems: +2

> -Studio: +0

> -Spelunkers Cavern: +2 (+4 if Overgrown Variant)

- Applied similar injections to the following interiors (this means Snare Fleas won't spawn on Vehicle Hanger since they didnt on Grand Armoury, and Mineshaft related equipment will spawn on Spelunker's Cavern etc.):

> -Grand Armoury --> Vehicle Hanger

> -Art Gallery / Mansion Alt / Rubber Rooms --> Cabin/Raven Manor

> -Flesh --> Raven Manor

> -Toy Store --> Vehicle Hanger

> -Mineshaft --> Spelunkers Cavern

> -SCP --> ACF

> -Flesh --> Raven Manor

- Spelunkers Cavern has been configured to change its appearance depending on the moon:

> -Normal --> Assurance, Vow, Adamance, Mazon, Offense, Artifice, Asteroid-13

> -Crystal --> Asteroid-13, Artifice

> -Frozen --> Rend, Dine 

> -Magma --> Offense, Arcadia

> -Overgrown --> Vow, Adamance, Mazon

> -Random --> SecretLabs, Titan 

- Reduced size of Midnight Sanctuary interior
- Increased Dam Scrap bonus from +4 --> +6 (Due to the amount of traps, namely the instakill ones)
- Made the entrance doors change to Mansion doors for the Museum, Raven Manor, Midnight Sanctuary, Studio and Gothic Monastery 

### Moons
- Maritopia is now exclusively populated with invincible enemies

### Weather
- Increased Foggy scrap value bonus from +20% --> +30%
- Increased Stormy scrap value from 30% --> 40% (Since Stormy now destroys Crates/Safes)
- Reduced chance of Cloudy weather, and blacklisted from Maritopia
- Solar Flare now disables the 2nd radar
- Added new weather injections to following interiors:

> -Hallowed: Now adds Raven Manor and Cabin to the interior pool

> -Majora: Now adds Raven Manor, SCP and ACF to the interior pool

### Moon/Interior Weight Changes

> **Assurance, Vow, Rend:**: Weights between Mineshaft, Deepcore Mines and Spelunkers Cavern have been split evenly, as they're all just Mineshaft variants

> **Gorgonzola**: ~~Grand Armoury~~

> **Espira**: ~~-Flesh, Store, Toy Store,~~ +Cabin, +Raven Manor, + Backrooms. Gothic Monastery chance lowered

> **Collateral (NEW):** 16% Storehouse/Vehicle Hanger/Storage Complex, 8% Facility/Foundry/PlayZone/Tower/Office/ACF, 1% Backrooms

> **Gorgonzola**: ~~Grand Armoury~~

> **Offense:** Gave half the weight of Mineshaft to Spelunkers Cavern

> **Adamance:** +Facility, +Foundry, +Spelunkers Cavern

> **Asteroid-13:** ~~Rubber Rooms~~, +ACF, +Spelunkers Cavern

> **Halation:** ~~Art Gallery, Store, Toy Store~~ +Studio, +Vehicle Hanger, +PlayZone

> **Atlantica:** ~~Atlantean Citadel, Art Gallery~~

> **Embrion:** +CabIn, +Raven Manor (They both have an Apparatus)

> **Arcadia:** +Spelunkers Cavern, +Vehicle Hanger, +Foundry

> **Altas Abyss:** ~~Store, Rubber Rooms,~~ +Raven Manor, +CabIn

> **Hydro (NEW)**: 25% Vehicle Hanger/Dam/Sub-Systems, 8% Drains/SCP/ACF

> **Mazon:** +ACF, +Spelunkers Cavern. Lowered weight of Storage Complex slightly.

> **Desolation:** ~~Grand Armory~~, +ACF. Lowered weight of Flesh slightly.

> **Gratar:** ~~Atlantean Citadel,~~ +ACF

> **Dine:** ~~Toy Store~~, +Raven Manor, +Spelunkers Cavern

> **Pinnacle: **Raven Manor is now the main interior, with the Museum moved to 2nd

> **Sorrow:** +Vehicle Hanger, +ACF

> **Secret Labs:** Gave half the weight of SCP to ATF

> **Etern:** +Studio, +Vehicle Hanger. ACF replaced Toy Store as the main interior, with PlayZone having an increased weight. Fixed Office and Tower weights.

> **Gloom:** ~~Deep Sewers~~

> **Artifice:** +Spelunkers Cavern, +ACF, +Storage Complex. Added extra weight to Office and Tower to keep the proportions the same.

> **Kast:** ~~Rubber Rooms~~, +ACF

> **Maritopia:** Is now just the Facility

> **Experimentation, March, Aquatis, Sanguine, Titan:** Largely unchanged other than simple interior swaps (see below)

-The following interiors were replaced, generally using the same/very similar weights to before:

> -Red Apartments --> Gray Apartments

> -Fractured Complex --> Foundry

> -Grand Armory --> Vehicle Hanger

> -Deep Sewers --> Sub-Systems

> -Art Gallery/Rubber Rooms --> Cabin/Raven Manor

> -Alt Facility --> Facility

> -Alt Mansion --> Mansion

> -Alt Mineshaft --> Mineshaft/Deepcore Mines/Spelunkers Cavern, depending on the moon

-The following interiors were not directly replaced on moons they were removed from:

> -Atlantean Citadel

> -Decrepit Store

### Items and Mechanics
- Added LethalPhones, adding a new way to communicate. Phones allow players to call eachother 1 at a time, at the cost of being cumbersome to handle and alerting nearby enemies among other downsides. With a switchboard, players can call the ship guy to communicate anytime, or to have their calls redirected to other players. Phones cost 30 to be unlocked, and the Switchboard can be unlocked for an extra 400.
- The Denomination Analyzer (for collecting coins) can be purchased for 500
- Increased Walkie slot price from 150 --> 300
- Added a Weed Killer slot, costing 150, in preparation for v80
- Reduced Green Flashlight price from 15 --> 5
- Cat food is now buffed to always keep cats quiet. Increased price from 5 --> 10
- Cats now follow Laser Pointers
- Reduced quota base increase from 800 --> 750
- Removed Jar of 999, Shockwave Gal Parts and Red Buttons from Wooden Crates
- Removed Red Buttons from free moons
- Muted Steve Le Dice
- Updated Cat Names

### Fixes
- Updated moon descriptions, largely removing references to removed content
- Updated some loading tips
- Disabled bugged Melanie Poster
- Made Redwood Titan Plushie and Nitroglycerin Crate 2-Handed
- Lowered carry weight of Melicious Mel
- Fixed weight bugs by enabling sciencebird's weight fix (Empty inventories will force your weight to be 0. Might bug out with some Dice Effects etc.)
- Fixed GhostDog spawn weights on Espira
- Fixed Aquatis interior spawn weights
- Fixed Atlantean Citadel failing to generate, causing infinite loading (Even though its removed now)
- Fixed some death screen messages
- Blacklisted most weathers from Oxyde
- Muted the Disco Ball music (can be re-enabled in config)
- Fixed Whiteboard, Worktable and Workbench not returning after an ejection
- Reduced the amount of furniture that shows up in the store each rotation to 3
- Disabled non-error logging for a bunch of mods
Bugs in the modpack pending fixes:
- Phones, once unlocked, persist into all save files even after ejection or making a new save. You must fully restart the game after buying the upgrade on a save to reset it, for the purpose of keeping it legit etc.
- Shy Guy is bugged after killing a player, so he is disabled for now
- Boombas dont spawn
- BellCrabs are bugged and prevented from spawning for the time being
- CodeRebirth Beartraps currently affect all enemies (Like Bees), so may need to be disabled fully until its fixed
- BioDiversity is disabled due to the teleporter conflict
- Nutcrackers setoff Seamines due to their shotgun collision

## 1.7.0
- Updated a bunch of mods
- Re-enabled ChuxiaFixes
- Added DiffozTweaks
- Added AlwaysInBounds, to TP OOB players back to Main/The ship
- Added CustomWormTiming, and made worms always emerge after a 1.5s delay rather than it being random
- Swapped FairAIFork for FairAI
- Swapped CustomDeathMessage for RandomizedTexts, and added new Death Messages, along with new Game Over + Spawn messages
- Added FurnitureLock, where some furniture has pre-defined spawn positions to save time and keep things organised
- Added StoreRotationConfig, with more furniture showing up each store rotation compared to before
- Disabled BioDiversity + Scopophobia due to bugs
- Added Midnight Sanctuary interior to Vow, March, Adamance, Espira, Atlas Abyss and Gloom
- Added back Derelict (+ DerelictFix) with a new rework
- Bozoros no longer has the christmas skin
- Fixed interior clamp size issues with Atlantean Citadel and PlayZone, causing players getting stuck on "Random seed"
- Deepcore Mines now spawns with a crystal room, with a gem inside (200-350), making it more profitable on average than the Apparatus
- Lowered Deepcore Mines scrap bonus from +4 --> +2
- Added a bunch of content tags to moons
- Gave aliases to all interiors to make configs for readable
- The Signal Translator is now unlocked by default
- Slimes, Bell Crabs, Circuit Bees, Roaming Locusts, Cutieflys, Peepers, Urchins, Tulip Snakes and Red Pills now are unable to open doors
- Fixed Bagpipe Ghost coin drop chance
- Fixed outside gift mimic spawns on Espira
- Added Corpse Crawlers (Spider reskin) and Creakers (Nutcracker reskin) to Hallowed weathers
- Nutcrackers and Harp Ghosts that spawn during Bloody Night only have a 50% chance to drop their item on death
- Blacklisted Cutieflys + Monarchs from respawning during Bloody Night
- Increased Blackout + Hallowed scrap value bonus from +55% --> +65%
- Increased Blackout + Forsaken scrap value from from +50% --> +60%
- Beehives, Sapsucker Eggs and enemy bodies now scale in value with the weather like all other scraps
- Cloudy's 0.5x scrap spawn rate and DustCloud's 2x scrap spawn rate now apply to Bee + Sapsucker spawns. This will only be effective where other daytime enemies are present in the pool. If Bees/Sapsuckers are the only daytime enemies, then this change does nothing
- Lowered the value of all enemy bodies min/maxes by approx 20%, to account for the new weather changes. Notable examples include:

> -Snare Fleas/Lootbugs/Baboon Hawks 25-35 --> 20-30

> -Tulip Snakes 15-25 --> 10-20

> -Spiders/Thumpers/Nutcrackers 50-70 --> 40-55

> -Giants/Dogs 100-110 --> 80-90

> -Coilheads 60-75 --> 50-60

> -Maneaters 90-100 --> 75-90

- Lowered spawn cap of Bees from 6 --> 3
- Blacklisted Cactus Giants during Snowy weathers
- Blacklisted Brackens from Grand Armory
- Blacklisted Snare Fleas from interiors with no roof
- Lowered Aquatis max daytime power from 11 --> 9
- Increased Espira max outside power from 2 --> 8, removed mimics
- Chance for Easter Eggs to explode once thrown is decreased from 25% --> 20%, since they are very effective against Sapsuckers
- Increased Rocket Launcher price from 500 --> 600 and Missile ammo from 100 --> 150
- Toxic Barrels from Derelict can now spawn on Gorgonzola, Halation, Embrion, Arcadia, Mazon, Etern and Kast
- Added Golden Skull (100-300) at a low weight to all moons, blacklisted from SDM
- Added Dynamite, Silent Dynamite and Big Dynamite to Mineshaft interiors and paid moons
- Kaguya fumos now stay after a wipe (value is set to 0)
- All vanilla suits are now unlocked by default
- Furniture can now be placed when under fear effect
- Added new Boot-up, Main Menu and Loading images
- Fixed Terminal Wiki+Discord link
- Removed BetterMenuSong, added PackCustoms config for changing the menu music and a new alt theme
- Removed CompanyCinematics
- Disabled LR footstep sounds for performance
- Ported all the trap curves manually to the latest DawnLib+LunarConfig, though there may be some inconsistencies

## 1.6.5
- Updated Scopophobia and LLL
- Updated LalalatteLoadstone (Swapped Blood Moon music for Black Fog's)
- Re-enabled LethalSettings
- Shifted loading text up more
- Updated some loading tips 

## 1.6.4
- Updated itolib, beanielib, Gothic Monastery, Facility Meltdown, and Lethal Nuke
- The Nuke now has new sound effects, and no longer gets setoff by Stun grenades / Easter Eggs placed nearby
- Decreased Tower map tile size from 1.5 --> 1.15 (Making the interior bigger)
- Removed Jimothy Core moon injections
- Made Floor Piano inaccessible, too much noise spam in the ship :(
- Lowered Espira max outside power from 3 --> 2
- Lowered Horseshoot crab group spawn count from 5 --> 3
- Sprinting on ladders is fixed!

## 1.6.3
- Removed YPlayBoombox (Thunderstore issue)
- Updated LalalatteLoadstone (Lowered Stormy + Halation music volume)
- Added a few more items to the merge command
- Lowered Cabinet power level from 3 --> 2
- Lowered Bozoros particle effects
- Increased Flaregun price from 60 --> 100
- Increased Flaregun ammo price from 20 --> 30
- Reduced Remote Radar price from 90 --> 80
- Increased Remote Radar battery capacity from 200 --> 300
- Increased Atlas Abyss inside curve to spawn enemies earlier
- Increased Gothic monastery random min/max size from 7 --> 10
- Enabled LobbyControl's radar names sync
- Lowered Halation max outside power from 3 --> 2
- Shifted Halation's outside spawns so Masked are the most common, followed by Old Birds, Nutcrackers and Butlers, and then Peacekeepers being the rarest 

## 1.6.2
- Updated Melanie's Voice
- Disabled ChuxiaFixes to try to isolate the teleporter-desync issue
- The Driftwood giant will now target and kill Monarchs
- The low chance for Monarchs to spawn outside has been removed from all moons (Lunar config's lack of fine-tuning spawn caps on moons causes the cap for other creatures to be reached way sooner now, resulting in the Monarch spawning more. It also just not a smart idea with how oppressive it is)
- Blacklisted the other Gals' parts from Safes (Terminal, Cruiser and Seamine)
- The Oxyde Tablet is no longer blacklisted from the sell command
- Added some more items to the merge command
- Increased Scp-999 Upgrade cost from 2k --> 3k
- Increased Bruce max cap from 1 --> 2
- Reduced Cutiefly max cap from 3 --> 2
- Re-enabled route-random command
- Removed outdated terminal homescreen again
- Lowered Espira max outside power from 4 --> 3

## 1.6.1
- Updated SellMyScrap, TerminalFormatter and Supercharger
- Added Thumper Bodies, Plushes, Fumos, Harps and many other scraps to the Merge command
- Disabled Chuxia's FixPlayerName patch, since thats a new one in v73 so hopefully thats the cause of the teleporter desync
- Disabled LobbyControl's radar sync name settings as well
- Lowered Majora Mask base value from 150-250 --> 117-147 (Which, due to the weather, is actually 285-475 --> 200-250)
- Lowered Majora Moon weather scrap value from +75% --> +70%
- Lowered Majora + Heatwave weather scrap value from +90% --> +80%
- Lowered Majora + Earthquake weather scrap value from +85% --> +75%
- Fixed Eclipsed + Majora weather scrap value from +0% --> +100%
- Hallowed weather now causes Arachnoheads to spawn inside and outside a bit
- Lowered Oxyde Tablet value from 40-60 --> 20-30
- Increased Deep Sewers random size min/max from 10 --> 14
- Increased Storehouse random size min/max from 6 --> 8
- Disabled the teleport command to avoid conflicts with getting the teleporter from storage
- Removed outdated "route" and "constellations" info from the terminal home screen
- Barbers, CountryRoadsCreatures, Jesters (Very rare), Butlers, Ghost Girl, Mistress, Coilheads and Bruce can now spawn on Oxyde
- Possibly fixed NightShift not appearing on Oxyde
- Increased Espira max outside power from 2 --> 4
- Increased outside masked chance on Espira slightly, and added the Sapsucker

## 1.6.0
### General
- Updated over a hundred mods
- Removed a bunch of old unneccesary configs

### Replacements
- LethalQuantities --> LunarConfig
- SmartItemSaving --> DawnLib
- FixPlayerName + NetworkMetricsFix --> ChuxiaFixes
- AdditionalNetworking --> AdditionalNetworking Experimental
- FacilityMeltdown --> FacilityMeltdown (Xu)
- 2-story Ship --> BiggerShip
- Arcadia --> Arcadia UPDATED
- LethalElementsBeta --> LethalElementsTheta
- SCPFoundationDungeon --> SCPFoundationDungeonPatched
- RollingGiant --> RollingGiant for v73
- LethalPresents --> LethalPresents (SoftDiamond)
- SpectateEnemies --> SpectateEnemiesFork
- AlwaysHearActiveWalkies --> AlwaysHearActiveWalkiesFork
- MoreCounterplay --> MoreCounterplayFork

### New Additions
- LCUltrawideCommunity (Resolution customisation)
- ImprovedLethalThings (Buffs to Hacking Tool, Pinger, and Rocket Launcher)
- IncreasedDeadlines (1 day is added to the quota every 5k goal is met)
- UnlockOnStart (We now start with the Loud Horn and 4 Green flashlights)
- SignalTranslatorUpgrade (Increases length of SignalTranslator messages)
- BetterLightning ("Random" lighting outside is now telegraphed so it can be dodged)
- Abort Teleport By Emoting (Self-explanatory)
- InstantBuy (When at the company, store-bought items are teleported straight into the ship)
- TooMuchScrap (Scraps can now be merged together in the ship, to help remove clutter and increase performance)
- Wesleys Weathers (4 new weathers)
- Combined Weathers Toolkit (Allows me to add my own custom combined weathers)
- WeatherInjector (Weather variables for moons can now be modified, and vanilla weathers can be forcefully added to any moon)
- Espira (New spooky free moon, Mansion themed)
- JackensteinApparatus (New enemy when Apparatus is taken)
- CompatibleSaves (Removes "Some save files are incompatible" popup)
- SavePlayerVolume (Player volumes save betweens sessions)
- LCLocalFixes (Namely fixing the playermodels bugging out when the ship is moving, and the ship monitor will draw a line to the elevator on the Mineshaft interior)
- V73dcfix (Fixes players being stuck in the lobby after a host leaves)
- ReviveDesyncPatch (Fixes issues with the game softlocking when it gets confused by player counts above 4 and/or players being revived)
- NicheTweaks (Fixes landmines still having collision after blowing up, adds a delay before being able to get dropship items to fix issues)
- LethalLevelLoaderUpdated, MonkeyInjectionLibrary, WaterAssetRestorer, Wesleys Ememy Variants, Generic Doorscript, Beanie Lib, TypeLoadExceptionFixer, MonoDetour, MonoDetour BepInEx 5

### Removals
- Black Mesa Moon + Interior (Temporary, will likely add back in a future update, i want to keep an eye on performance for now)
- High Quota Fixes
- ShipWindows (Incompat with BiggerShip)
- CelestialTint (Detailed moon models when in orbit, pointless without ShipWindows)
- LethalMoonUnlocks (Moon discounts)
- Ghost Codes (Ghost Girl / Haunted Moons affecting electronics and objects)
- Fair AI (Turrets and other traps being able to harm enemies under the right conditions)
- DisableLethalThingsDartScanNode, LEBWeatherFix, ShyGuySettings

### Mechanics
- Largely removed Overtime Bonus by making it only consider the amount of scrap sold instead of the quota, making it less OP early-game and discouraging repeated resets Quota 1 for a high-roll
- The quota now increases by 1 day every 6k- threshold that is hit
- Changed the following upgrade costs:
> -Flashlight slot 300 --> 200

> -Walkie slot 250 --> 150

> -Utility slot 300 --> 200

> -Spray Paint slot 200 --> 100

> -Weapon slot 500 --> 400

> -Ammo slot 150 --> 100

> -BodyCam 300 --> 200

> -BioScan Upgrade 500 --> 400

> -SHRIMP Dispenser 500 --> 400

> -Inverse Teleporter 425 --> 250 (Bugged atm)

> -Signal Translator 255 --> 200 (Bugged atm)

> -All CodeRebirth Gals cost 2000

- Reduced company buying rate outside of deadline day from 90% --> 85%
- Equipment is now automatically recharged in orbit
- You now start with the Loud Horn and 4 (green) flashlights!
- You now keep 1 item (your held item) when using the Inverse Teleporter
- Signal Translator messages can now be longer
- Reduced Zap Gun cost from 400 --> 300
- Increased Apparatus value from 200 --> 250
- Reduced Hacking Tool connect time from 8s --> 5s
- Reduced Hacking Tool Door cooldown from 5s --> 1s
- Hacking tools now cause Landmines to explode once hacked
- Missiles can now be bought for 100 to reload the Rocket Launcher
- Increased Poltergheist "Misc" cost (Loud Horn, Red Button etc.) from 5P --> 25P
- Made a bunch of cosmetic furniture free!

### Moons
- The difficulty rating of moons now changes depending on the current weather to make them more accurate
- Each tier of moons now apply a bonus scrap value multiplier, which may then change between updates. The following bonuses are:
> - Tier 1 (Free Moons, Atlantica) = 1x

> - Tier 2 (150+) = 1.1x

> - Tier 3 (750+) = 1.25x

> - Tier 4 (1500+) AND Embrion = 1.5x

> - Tier 5 (6000+, Maritopia Exclusive) = 100x
- Added Espira, a spooky early-game moon with early dogs and mansion enemies, but in small quantities paired with profitable interiors and a small interior size
- Lowered Embrion item min/max count from 20-22 --> 12-16, but gave it a unique 1.5x value multiplier on items
- Increased Gratar item min/max count from 24-26 --> 28-32
- Increased Arcadia item min/max count from 26-28 --> 28-32
- Aquatis now has it's guaranteed Shovel + Boombox spawns outside again
- Disabled Arcadia's "Forced" enemy spawns
- Arcadia, SecretLabs, Gloom and Kast can no longer have Stormy weather, whilst Bozoros & Dine can have it now
- Vow, March, Gratar, Rend, Titan and Maritopia can now have Rainy weather
- Aquatis, Bozoros, Mazon and Titan can now have Flooded weather
- Aquatis, Rend, Dine and Artifice can now have Foggy weather
- Lowered Assurance Daytime probability range, making daytime spawns (Bees, Cutieflys etc.) less chaotic, consistently sitting around 7 power or so now
- Lowered Atlas Abyss' Daytime probability range and power, making less daytime spawns occur on average
- Lowered Mazon max outside power from 12 --> 10
- Lowered Bozoros announcer volume
- Lowered Bozoros Balloon price from 15 --> 5
- Moons no longer have their numbers in their name to declutter them
- Oxyde is now unlocked by default to workaround issues with it's unlock
- Snowmen now spawn outside on Snowy moons
- Adjusted some moon's difficulty levels to be a bit more accurate:
> -Gratar B+ --> B-

> -Sorrow S- --> A+

> -Secret Labs A+ --> A

> -Titan A --> A+

> -Artifice S++ --> S

> -Mazon B --> C+

> -Halation A+ --> A

> -Embrion A --> S-

### Weather
- The weather system has been soft-reworked, with the following behaviour:
> -Weathers are now split into types: Clear, Hot, Cold, Wet and Events

> -Every weather has a 70% chance to change to another weather of the same type (Such as the same weather or similar, like Snowfall --> Snowfall again, or Snowfall --> Blizzard)

> -Every weather has a 25% chance to change to a different type altogether. Clear can become Hot/Wet/Cold, Wet can only become Clear, and Hot/Cold can only become Wet. This creates a cycle, whilst preventing crazy changes like Heatwave --> Snowfall, as a Hot weather cant become a Cold weather etc.

> -Event weathers are a 5% chance to occur at all times, and include stuff like Eclipsed and Meteor Shower. When one occurs, it has a 50-50 chance to either go back to clear or pick another random event!

> -Combined weathers still follow the same rules as before

> -The result of the rework is weather is more predictable now, as 70% of the time it will be the same type next (50-50 if its a special event), with a 25% chance to swap to a different type and 5% to be something more random and chaotic.

- Added new weathers:
> -Earthquake (Event, periodically tremors the ground and makes some rocks fall through)

> -Forsaken (Event, adds a Bracken + Ghost Girl reskin to the enemy pool)

> -Hallowed (Event, spawns Skull traps outside)

> -Hurricane (Wet, spawns some scraps outside, obscurs vision, trees are thrown at you periodically)

> -Bloody Night (Event, reworked Blood Moon to only occur at the end of the day, where enemies revive on a short cooldown, more Masked + Indoors Dogs + Outside CountryRoadsCreatures)

- Added new weather variants:
> -Light Fog (Swaps between Cloudy and Foggy)

> -Risk of Rain (Goes from Cloudy > Rainy > Stormy)

> -Risk of Rain 2 (Goes from Cloudy > Rainy > Hurricane)

> -Flash Flood (Swaps between Rainy and Flooded)

> -Mini Meteor Shower (Turns to Meteor Shower right at the end of the day)

- Added new weather combos:
> -Heatwave + Majora

> -Blackout + Snowfall

> -Blackout + Majora

> -Blackout + Forsaken

> -Blackout + Hallowed

> -Toxic Meteors (Meteor Shower > Toxic Smog)

> -Meteor Shower + Earthquakes

> -Majora + Earthquakes

> -Snowfall > Blizzard

> -Blizzard > Snowfall

> -Aurora Borealis (Rename of Snowfall + Solar Flare)

- DustClouds acts as a reverse-cloudy, causing 2x the amount of scrap to spawn in, but with only 0.75x the usual value.
- Hallowed increases the chance for Mansion related interiors to spawn, even on moons where they don't spawn normally!
- Random lighting from Stormy and enemy spawns in Eclipsed now scales with the moon tier
- Toxic Smog, Tornados and Hurricanes now prevents Bees, Boom Birds, Manticoils, Roaming Locusts, Nemos, Cutieflys and Baboon Hawks from spawning
- Meteor Showers prevent the same enemies from spawning as Tornados, as well as Redwood Giants.
- Bees will not spawn during Flooded or Snowfall/Blizzard, but will spawn 2x as much during Heatwaves
- Ducks spawn 2x during Heatwaves
- Baboon Hawks will not spawn during Flooded
- 0.5x Aquatic enemies (Bruce etc.) will spawn during Heatwaves, and 2x will spawn during Flooded.
- An extra 10% more Mansioney/Spooky enemies will spawn during Foggy, Forsaken and Hallowed weather, with 50% more CountryRoadsCreatures and Indoors Dogs too
- An extra 50% more vision related enemies (Lockers, CountryRoadsCreatures, Shy guys, Barbers, Coilheads etc.) will spawn during Blackout weather
- CountryRoadsCreatures can spawn outside during Hallowed, Forsaken, Eclipsed, Blackout and Bloody Night weathers
- 3x as many Worms will spawn during Earthquakes, and they can spawn indoors
- No robotic enemies besides Old Birds will spawn during Solar Flare weather
- No Ogopogos spawn during Snowy weathers
- All combined weathers combine custom spawn effects (E.g. Aurora Borealis will see Bees unable to spawn because of the snow, AND robot enemies unable to spawn because of the Solar Flare)

### Enemies
- Jackenstein is a new enemy that spawns 25% of the time when the Apparatus is taken
- Some enemies (typically smaller ones) are now killable via Quicksand!
- Tulip Snakes are now capped at 6, and spawn in groups of 3 instead of 4
- Cutieflys now despawn after 1/2 of the day has passed, similar to manticoils
- Added Lockers back to Assurance and Atlas Abyss
- Removed Slenderman from Gloom natural spawns
- Removed the extremely rare outside CountryRoadsCreature from forested moons, as this will now be a weather-specific thing
- Increased Locker and Jimothy weight on Gratar, lowered Cabinet weight
- Peepers now no longer spawn on Maritopia, Asteroid-13, Desolation, Black Mesa, Gorgonzola and Pinnacle. They already did not spawn on Titan and Embrion
- Lockers no longer spawn on Mansioney interiors
- Removed outside Rolling Giants
- Shy guy no longer spawns in the Grand Armoury, and has a 2x spawn multiplier on the SCP interior along with SCP-999
- Shy guy no longer spawns on Atlas Abyss
- Maneaters have a 1.7x spawn multiplier in Deepcore Mines just like in vanilla mineshaft
- Spiders have a 1.5x spawn multiplier in The Dam
- Mansioney enemies (Ghost Girl, Nutcrackers, Butler, Jester etc.) have a 1.25x spawn multiplier on Mansioney interiors and the Rubber Rooms
- Nutcrackers have a 1.25x spawn multiplier in the Toy Store
- Ducks have a 2x spawn multiplier in the Liminal Pools + Pool Rooms
- Mannequins (Coilhead reskins) have a bonus spawn chance on the Store interior
- Ghost Dogs, Polterbugs (Lootbugs), Triplet (Ghost girl) and Phantom Brackens are new reskins that appear on Espira

### Interiors
- Reset interior size clamping inside of LunarConfig. This might result in interiors being smaller/larger than expected, resulting in more rebalancing needing to be done
- Added Wesley's Facility, Mansion and Mineshaft reskin to every moon with those associated interiors, splitting the weight 50-50 between them
- Added interiors to expected moons (Decrepit Store to Embrion, all new interiors to Titan/Secret Labs etc.)
- Added Drains to Experimentation, Aquatis, Halation, Arcadia, Mazon and Sorrow
- Added Deep Sewers to Aquatis, Halation, Arcadia, Mazon and Sorrow
- Swapped Red Apartments on Experimentation for Deep Sewers
- Swapped Deepcore Mines on Offense for Deep Sewers
- Swapped Mineshaft on Adamance for Drains
- Added Decrepit Store to Atlas Abyss and Gloom
- Swapped Gothic Monastery on Dine for Decrepit Store
- Swapped Art Gallery and Gothic Monastery around on Atlas Abyss, making Gothic Monastery the new main interior there
- Lowered PlayZone and Dam chance on Halation, made Toy Store + Decrepit Store + Red Apartments tied for the main interiors on Halation
- Added Deepcore Mines to Gorgonzola since it supports the Cheese-caves
- Gave Drains +4 scraps for the lack of Apparatus
- Gave Decrepit Store +4 scraps for the hassle when taking Apparatus
- Gave Spooky Manor +2 scraps like the normal Mansion
- Gave Expanded Facility +2 scraps due to Electric Gates
- Removed interior size randomness from most interiors, with the most affected being Liminal Pools, Museum, Facility (Large variant) and Mansion. This means when an interior spawns on the *same moon*, the size of it will generally be consistent each time you go there (*shape* is still random ofc), which makes balancing much easier. Interiors will still change in size *between* visiting *different* moons like normal.

### Traps
- Removed Explosive Beartraps
- Reset Acid Spitter trap colour back to default
- Cranes are now only a 10% chance on Pinnacle, Artifice and Kast
- Increased spawns of Teleporter Traps on many modded moons
- Generally, all moons now have a chance for "Teleporter Trap Hell" (9~ traps), but average 0-5
- Added Gift Mimics to Asteroid-13, Gratar and Desolation (Since Gifts now spawn there)

### Scraps
- Disabled Peepo Can and Popcorn
- Fixed CruiserGal, TerminalGal and SeamineGal spawn weights
- Fixed Blahuce weight on non-aquatic moons, removed from Kast
- Fixed Niko plush weight on Sanguine
- Lowered Rolling Giant poster weight on Rend
- Maritopia now consists of purely Fumos/Plushes
- Increased spawn weights for higher-value scraps on Kast, lowered Groan Tube weight
- Increased Slender Page weights on Gloom to match other spooky moons
- Slender pages and ShyGuyPaintings have a 1.5x spawn multiplier during Forsaken weather
- ShyGuyPaintings have a 1.5x spawn multiplier on the SCP interior
- Increased Gift weights on moons that had them at low weights previously
- Added Gifts to Gratar, Desolation and Asteroid-13
- Gifts now have a 2x spawn multiplier during Snowfall/Blizzard weather
- Increased Gift chance to spawn an enemy from 50% --> 75%
- Nitroglycerin Crates, Detonators and Mole Diggers (Mining stuff) now have a 1.5x spawn multiplier on Mineshaft-esque interiors
- Added Chainsaw to all forested moons
- Weapons now have a 2x spawn multiplier during Eclipsed and Blood Moon weather
- Replaced most "normal" scraps on Desolation with Body part scraps
- Added Body part scraps to Atlas Abyss, Gloom and Espira
- Body part scraps are now injected into the Flesh and Slaughterhouse interiors
- The Cirnonium Spear is now injected at a low weight on the SDM interiors
- Added Big Red Button to Gloom, Asteroid13, Atlantica, Etern, Desolation, Aquatis, Adamance, Offense, Halation, Embrion, Bozoros, Mazon, Titan
- Removed low/mid value scraps from Embrion, increased weight of Nukes, Cats, Slenderman Pages, Shy Guy Paintings, Punishing Birds, Big Red Buttons, Nitroglycerin Crates, Detonators and Rodriguez
- Buffed the following item min/max values:
> -Cirnonium Spear 30-50 --> 60-100

> -The Saint 42-56 --> 90-100

> -Sacrificer 34-46 -->  34-90

> -Chronos 24-28 --> 50-60

> -Gambler 20-26 --> 50-60

> -Surfaced Dice 30-42 --> 40-50

> -CodeRebirth Dice 30-42 --> 40-50

> -Rusty Dice 18-32 --> 30-120

> -Steve Le Dice 1-2 --> 1-100

> -Chainsaw 38-44 --> 40-50

> -Silhy Fumo 1-180 --> 1-200

> -Slenderman Pages 50-120 --> 70-120

> -ShyGuyPainting 90-150 --> 120-180

> -Oxyde Tablet 10-20 --> 40-60

> -Marrow Splitter 20-40 --> 60-100

> -Ribcage 8-25 --> 44-56 (Matching Bottles)

> -Foot 6-21 --> 28-62 (Matching Tragedy Mask)

> -Tongue 3-15 --> 48-104 (Matching Perfume Bottle)

> -Ear 2-13 --> 58-79 (Matching Wedding Ring)

> -Bone 6-14 --> 18-90 (Matching Red Soda)

> -Hand 4-11 --> 28-62 (Matching Comedy Mask)

> -Knee 8-17 --> 40-80 (Matching Golden Cup)

> -Heart 24-99 --> 102-210 (Matching Gold Bar)

## Cosmetic
- Adding loading music for Earthquakes, Hallowed, Forsaken, Hurricane, Blood Moon and Black Fog
- Fixed loading music not working properly for Combined Weathers

## Fixes
- Disabled Non-Error logging for Arachnophilia, Mirage, FacilityMeltdown, Runtime Icons and CullFactory
- Fixed Landmine muting not working with LCLocalFixes
- Swapped Loading Music changes of IKEA onto Maritopia

## 1.5.2
- Updated RuntimeIcons BetterRotations
- Force-unlocked Oxyde from the beginning to fix incompat with LethalMoonUnlocks
- Blacklisted Tornado from Galetry, Black Mesa, Asteroid-13, Secret Labs and Halation
- Blacklisted Flooded from Gratar due to performance issues
- Reduced Maneater spawn chance on Gorgonzola
- Fixed spawn weight of Niko plush on Experimentation
- Fixed length of the SDM loading tip

## 1.5.1
- Updated a few mods
- Removed LethalBestiary and TerminalAPI
- 0'd out BioDiversity, Emergency Dice and CountryRoadsCreature default spawn config values
- Reduced Poltergheist Roll Dice power needed from 51 --> 50
- Lowered Poltergheist Ghost Volume
- Temporarily disabled Shy Guy Paintings due to bugs

## 1.5.0
### General
PLEASE NOTE: The pack is still v72, a v73 update will come in the near future!
- Removed IKEA, LethalCasino, NightOfTheLivingMimic, CodeRebirthLib, DeadNBored and DoorlessStorage
- Added DeadAndBoredFork, LoadingInfo, ScanShipEverywhere, SmartEnemyPathfinding, CustomDeathPenalty, PomPom suit (for Bont), UmamusumePlayerModels, JigglePhysicsPlugin, SellMyScrap, ShipInventoryUpdated, LethalMoonUnlocks, LegendWeathers, SoundAPIWeatherBinding, Poltergheist, BarberMaterialTweaks and RuntimeIcons BetterRotations 
- Added MouseSensitivityIncreaser (Disabled by default)
- Updated CodeRebirth and Emergency Dice, added DawnLib as a dep
- Removed SilentLandmines, added functionality to ZetasPackCustomisations
- Updated ZetasPackCustomisations and BetterMenuSong
- Due to a new CR bug, items now count as collected outside the ship. For record runs, any items that get saved outside the ship must be disposed of and not kept

### Traps
- AC Units have been removed from all moons
- Landmines now have their flashing red light added back, but remain muted
- Spike traps now have a grace period when people inverse in under them (LethalFixes)
- Cacti can no longer be destroyed via fists
- Crane disable time increased from 30s --> 60s
- Lowered Crane chance on Offense from 50% --> 10%
- Reworked Beartrap spawns, so the following moons now consistently spawn this many clusters:
> - 1: Experimentation, Assurance, Secret Labs

> - 2: Vow, Offense, Halation, Atlantica, Titan

> - 4: Solace, March, Aquatis, Adamance, Asteroid-13, Atlas Abyss, Mazon, Desolation, Gratar, Rend, Dine, Etern, Gloom, Artifice, Kast, Black Mesa, Maritopia

> - 8: Gorgonzola, Thallasic, Embrion, Arcadia, Bozoros, Sanguine, Pinnacle, Sorrow, Aurarlis

- Reworked SAM spawns, so the following moons now spawn this many:

> - None: Experimentation, Assurance, Vow, Atlas Abyss, Black Mesa, Halation, Gratar, Rend, Titan, Gloom

> - 10% chance for 1: Solace, March, Gorgonzola, Offense, Adamance, Atlantica, Embrion, Sanguine, Dine, Artifice, Secret Labs

> - 1: Aquatis, Thallasic, Asteroid-13, Arcadia, Bozoros, Mazon, Desolation, Etern, Maritopia, Kast

> - 2: Pinnacle, Sorrow, Auralis

### Enemies
- Added back Driftwood Giant to all moons
- Driftwoods now target Urchins, Boom Birds, Nutcrackers, Brackens and Maneaters
- Removed Duck from all moons due to a bug
- Increased Coilhead min time to explode from 0.5s --> 3s, and decreased max time to explode from 5s --> 4s, making it a more consistent window
- Coilheads now drop their head on death if players grab them quick enough
- The Duck now has a 2x spawn rate during a Heatwave
- Increased Duck spawn curve to 1x for the entire day
- Snailcat now has a 1.5x spawn rate during Rainy, Stormy and Flooded
- Rabbit Magician and Manor Lord now have a 2x spawn rate during Foggy, Eclipsed, Solar Flare, Blackout, Snowfall and Blizzard
- CountryRoadsCreatures now have a 0.25x spawn rate at the start of the day, increasing to 1x halfway through the day
- CountryRoadsCreatures can now rarely spawn outside on Vow, March, Solace, Sanguine and Desolation, where they can only spawn after 85/100 of the day has passed.
- Coil-Crabs no longer spawn on Titan
- Reduced Boomba cap from 4 --> 2
- Boombas now have their roaming and beeping noises muted, making them much more stealthy
- Increased Spider cap from 1 --> 2
- Increased Harpist cap from 2 --> 3
- Reduced Bagpipe Ghost HP from 6 --> 4
- Set Enforcer Ghosts to 0 Power Level
- Increased Shy Guy cap from 1 --> 2
- Reduced Thumper power level from 3 --> 2
- Increased Peacekeeper cap from 1 --> 2
- Increased Nancy cap from 1 --> 2
- Fixed Red Pill and Monarch spawn curve
- Increased Scp-999 and Nancy spawn curve at the start of the day from 0.5x --> 0.75x
- Reduced Rabbit Magician Power Level from 3 --> 1
- Increased Rabbit Magician spawn curve to 1x for the entire day
- Increased Rabbit Magician spawn weights on all moons
- Increased Cutiefly power level from 0.5 --> 1
- Decreased Cutiefly cap from 6 --> 3
- Ghost Girl / Haunted Moons can no longer mess with the Ship Door or corrupt terminal credits
- Lowered min amount of Vain Shrouds needed for Kidnapper Foxes to spawn from 25 --> 5
- Red Pill and Void Heads can now spawn from Gifts (If you are very unlucky)
- Masked (and possibly some modded enemies) can now use the Elevator properly on modded moons
- Masked can now pathfind to Fire Exits and use them instead of just always going to Main Entrance
- Increased chance for Masked to drop items from 25% --> 33%
- Improved the textures of Barbers to be a bit more detailed and less like a placeholder
- Bees now roam less on Adamance and March
- Massively increased Coin Drop chances from enemies:

> -Baboon Hawk, Lootbug Bug 2% --> 5%

> -Thumper, Spider 15% --> 30%

> -Maneater 80% --> 100%

> -Bracken 30% --> 100%

> -Forest Giant 40% --> 100%

> -Nutcracker 25% --> 50%

> -Dog 15% --> 50%

> -Masked 3% --> 10%

> -Butler, Manticoil 10% --> 50%

> -Maid 10% --> 100%

> -Driftwood Giant 25% --> 100%

> -Cactus Giant 5% --> 50%

> -Janitor 3% --> 100%

> -Monarch 30% --> 50%

> -Redwood Titan, Old Bird 40% --> 100%

> -Jester, Coilhead, Slime, Barber, Spore Lizard 50% --> 100%

> -BellCrab, Enforcer Ghost 15% --> 50%

> -Boom Bird, Peeper, Centipede, Tulip Snake 1% --> 5%

> -Bagpipe Ghost 15% --> 100%

> -Harp Ghost 5% --> 50%

> -Nemo 5% --> 100%

> -Sapsucker 75% --> 100%

> -Urchin 0% --> 2%

> -Aloe, Ogopogo 0% --> 100%

### Weather
- Added Majora Moon weather
- Temporarily blacklisted Blood Moon from all moons due the respawn timer bug
- Re-enabled Tornado weather
- Added many rare combinations of Majora Moon with other weathers
- Lowered Foggy scrap value from +25% --> +20%
- Increased Heatwave scrap value from +15% --> +20%
- Increased Stormy + Flooded value from +40% --> +45%
- Increased Stormy + Solar Flare value from +35% --> +40%
- Increased Snowfall + Solar Flare value from +35% --> 40%
- Increased Foggy + Solar Flare value from +35% --> +40%
- Increased Foggy + Snowfall value from +40% --> +45%
- Increased Foggy + Flooded value from +40% --> +45%
- Increased Eclipsed Flare value from +50% --> +55%
- Increased Blackout + Snowfall value from +45% --> +50%

### Moons
- Removed IKEA fully, replaced with Maritopia
- Removed the "Exterior" part of every moon description that i added after landing, as it's usually too wordy and not particularly helpful. Players wanting to know more about the moons can use the modpack wiki now
- Removed Solace in exchange for Halation
- Removed Triskelion in exchange for Mazon
- Removed Auralis+StarlancerZero in exchange for Kast
- Decreased Gorgonzola difficulty level from B- --> C+
- Increased Arcadia scrap count from 24-26 --> 26-28
- Removed outside Barbers from Bozoros
- Increased outside Safes/Wooden Crates on Bozoros from 1 --> 2 each
- Removed outside Lootbugs from Atlantica, increased Driftwood Giant spawns there
- Fixed(?) outside pathfinding on Atlantica, so Mantis Shrimps dont come into the ship
- Lowered Scrap-E/Janitor chance on Oxyde
- Added Rabbit Magician to Desolation and Etern
- Increased Harp Ghost spawns on Atlas Abyss

### Interiors
- Caves in the Mineshaft/Deepcore Mines can now have a "Slate" texture on any moons where they had the "Gravel" textures
- Removed Red Apartments from Thallasic, increased weights for Liminal House and Mansion
- Added SCP Foundation Interior back to Titan, Embrion, Sorrow, Etern, Asteroid-13 and Artifice
- Removed Liminal Pools from Artifice
- Made Halation mostly the Toy Store, Red Apartments, and other domestic/modern interiors
- Made Mazon mostly the Storage Complex interior, with a mix of low-weight industrial interiors
- Made Kast mostly the Office interior, with a mix of popular other interiors at lower weights
- Made Maritopia an even mix of the Red Apartments, Backrooms, Flesh, Grand Armoury, Facility and Art Gallery interiors
- Made PlayZone smaller, and increased scrap bonus from +2 --> +6

### Player
- You can now sprint on ladders
- Added Gambler + Steve Le Dice to reserved utility slot
- No credits are lost anymore when a player dies if their body is retrieved
- No credits are lost at all when players die at the company
- Reduced Quota Base increase from 900 --> 800
- Quotas now increase by 2% per player death (where the body isn't recovered)
- Quota RNG is mostly removed, quotas now increase more consistently across different runs
- The Ship / Main Entrance can now be scanned from any distance, so long as you are looking in the right direction
- When loading, text will now show who in the lobby is still loading the moon

### Store / Ship
- Piggy Bank + Floor Piano is now free!
- Scraps can now be stored in the ship chute and retrieved via the terminal, improving performance. Some scraps are blacklisted though, such as Whoopie Cushions and weapons.
- Selling can now be done via terminal commands, bypassing using the company desk. Some scraps will still need to be manually sold however, such as weapons/dice etc.
- Enabled "Route random" command, which costs 600 and takes you to a random moon, which can include more expensive paid moons. Will be disabled in v9, Special Packs, Ironmans and the Challenge Pack, and will be cheaper in the Party Pack
- Increased Bioscan base cost from 30 --> 50, but decreased upgrade price from 900 --> 500
- Moons now have a 4% chance each to go on sale, for between 25% and 50% off. This discount is rerolled every day past day 1, but is reset as soon as you route somewhere.

### Scraps
- Added new CodeRebirth plushie scraps to all moons: 999, ACUnit Gal, Cactus Budling, Cruiser Gal, Driftwood Menace, Duck, Guardsman, Janitor, Manor, Mistress, Monarch, Nancy, Peacekeeper, Rabbit Magician, Redwood Titan, Seamine Tink, Shockwave Bot, Snail Cat, Terminal Bot, Transporter
- Added back the Marrow Splitter to all moons
- Added Peepo Can to all moons
- Increased Duck Grape min/max value from 0-100 --> 75-150
- Changed Duck Lemonade min/max value from 50-200 --> 125-175
-  Increased ShyGuyPainting min/max value from 60-124 --> 90-150
- Increased Puppeteers Needle value from 32-64 --> 60-80
- Increased Puppet Doll value from 32-64 --> 150-200 (All Puppets turn into the scrap when the associated Manor Lord is killed), now making the Manor Lord a high-profit boss-like enemy
- Removed Haemoglobin Tablet from StarlancerZero, Embrion, Asteroid-13 and Bozoros
-  Fixed Guitar, Accordion, Recorder and Violin weights on Thallasic, Gratar, Etern, Atlantica and Desolation
- Added Melicious Mel and Melanie Drawing to all moons at a low weight
- Added Cirnonium Spear to Desolation and Asteroid-13
- Increased Cirnonium Spear weight on Etern, Sorrow, Bozoros, Pinnacle, Gloom, Arcadia, StarlancerZero, Embrion, Atlas Abyss, Auralis, Triskelion, Rend and Dine
- Decreased Surfaced Dice spawn weight
- Increased spawn weight of all other Dice slightly
- The following moons now have 3x boosted Dice spawns:

> -Gloom (Saint)

> -Desolation (Sacrificer)

> -Mazon (Rusty)

> -Experimentation (Gambler)

> -Thallasic (Steve Le Dice)

> -Atlantica (Chronos)

> -Embrion (Code Rebirth Die)

> -Aquatis (Surfaced Die)

- All enemy bodies are now a bit lighter, and modded enemy remains are very light
- Buffed the value of many enemy bodies slightly:

> -Snare Fleas, Lootbugs 15-30 --> 25-35

> -Spiders, Thumpers 40-60 --> 50-70

> -Baboon Hawks 15-30 --> 20-35

> -Coilheads 50-60 --> 60-75

> -Forest Keepers 80-100 --> 100-110

> -Manticoils 10-15 --> 20-25

> -Tulip Snakes 10-20 --> 15-25

### Fixes
- Fixed main menu text colour and improved Rich Presence details
- Fixed crate info in moon descriptions
- Fixed bioscanpatch name on the Whiteboard, Re-organised the list of Whiteboard commands
- Disabled LethalResonance outside daytime ambience sound replacements and company ambience music, so it doesn't conflict as much with our loading music
- Disabled non-error logs for SolidLib, LogNeuter, YPlayBoombox, BioDiversity and DawnLib
- Fixed Harp Ghosts, Bagpipe Ghosts and Enforcer Ghosts not dropping coins
- Improved rotations of many scrap icons
- Updated Cat and Snailcat names
- The default difficult for any moons will be "?" until altered (Added for any new moons that could be added to the pack)
- Moved Chameleon from the "clientside" to "Cosmetic" section of the pack

## 1.4.1
- Removed Cranes from Triskelion
- Fixed Readme

## 1.4.0
- Updated some mods
- Removed LethalEscapeUpdated, added back StarlancerEnemyEscape
- Removed ConstantBuyingRate, added custom functionality inside of ZetasPackCustomisations which now makes the buying rate 90% outside of the final day
- Added EnhancedTweaks, now showing the seed at the bottom of the screen and made the "New Profit Quota" text much faster
- Added Extend Deadline, whereby you can buy another day for the Quota for 2k (increasing by 100 each time)
- Disabled Atlas by default
- Adjusted the quota scaling, so now earlier quotas are higher than before, but they scale less exponentially, so later quotas don't increase as fast.
- Massively reduced outdoors spawns for Bozoros, hopefully increasing performance
- Removed Spore Lizard and Bee spawns on Bozoros as they are now guaranteed forced spawns in the Bozoros update
- Outside Butlers on Bozoros are now capped at 1
- SAMs no longer spawn on Bozoros
- Cranes no longer spawn on Auralis
- Increased spawn rate of Scp-999 and Nancy at the start of the day from 0.3x --> 0.5x
- Nancys now spawn in pairs
- Lootbugs can no longer use Dice (Will be enabled for the Challenge packs etc.)
- Cacti now spawns on Experimentation
- Mistress now has a 2x spawn multiplier during Snowfall, Blizzard, Eclipsed, Blackout and Solar Flare, and has a 3x spawn multiplier during Foggy
- Cactus Giants now have a 2x spawn multiplier during Heatwave
- Redwoods no longer spawn during Tornado or Meteor Shower
- Jimothys, Nancys, Peacekeepers, Guardsmen and Scrap-E no longer spawn during Solar Flare
- Removed CodeRebirthDie from Reserved Utility Slot (As it is two-handed)
- Added Sacrificer to Reserved Utility Slot and Wooden Crates again
- Fixed Sacrificer and Rusty not spawning on moons
- Blacklisted Tornado from spawning temporarily due to a bug
- Oxygen now slowly increases whilst inside an interior like it does outside on habitable moons
- Oxygen now refills twice as fast as before in the ship when the doors are shut
- Marked Thallasic as an Ocean moon for Celestial Tint
- Your modlist hash code is now sent into the chat upon loading a moon
- Disabled Non-error logs from LethalConfig and Loadstone
- Updated some Loading Tips 

## 1.3.9
- Updated some mods
- Reverted 2-story ship back to 1.2.8 to try and avoid the new "old ship walls reappearing" bug on reload
- Increased spawn weight for Gal parts, Melicous Mel, and Oxyde Tablet
- Increased sell value of Gal parts
- Reduced spawn weight for ShyGuyPainting
- Prevented Haemoglobin Tablet from spawning

# 1.3.8
- Updated some mods
- Removed StarlancerEnemyEscape, added LethalEscapeUpdated
- Removed Marrow Splitter due to issues
- Lowered Terminal Gal cost from 2500 --> 1000
- Lowered 999 Gal cost from 3000 --> 1000
- Lowered Seamine Gal cost from 2500 --> 1000
- Lowered Shockwave Gal cost from 2500 --> 1000
- Lowered Pinger price from 60 --> 10
- Increased Flaregun price from 30 --> 60
- Disabled Utility Belt from Wooden Crates and Reserved Utility Slot
- Increased Quota base increase from 300 --> 400
- Increased Quota steepness from 3.35 --> 3.5 (Quota will not increase as fast now)
- Disabled Freebird replacement for Toy Store trapped chests by default (can be enabled clientside)
- Disabled LethalResonance day music by default, to hopefully prevent it playing over LalalatteLoadstone 

# 1.3.7
- Updated some mods
- Added ModlistHashChecker, meaning a hash is printed into the chat whenever you land, and this same hash is used when you load the pack to check if you have modified it at all. This acts as a warning for catching cheaters in events, as well as helping with pack record validity. The hash will only be updated for a pack once all the changes are finalised, meaning the main menu error will always appear in betas of a pack update, making it more clear you are in fact playing a beta. Besides that, it is purely cosmetic.
- Added EntranceTeleportOptimisations, with the main feature being you will now see "Nearby Activity Detected" on an interior's Exit's to warn you of outside enemies nearby
- Added ConstantBuyingRate, meaning it will always be 100% sell value at company. This means you can sell early to buy gear more easily mid-run, at the cost of having to pay again to route to a paid moon. Also means you can sell after day 1 at full value without having to pointlessly land+leave 2x to go to day 4
- Fully removed the Cooking Mod
- Removed the Greenhouse interior from all moons
- Snowfall and Blizzard now loop in on themselves less often
- Fixed default AC unit, SAM and Beartrap spawn curves. As a result, Beartraps spawn on way less moons now generally speaking, especially free moons. These spawns will likely be increased again in a future update.
- Lowered Atlantica difficulty from A* --> B*
- Raised Aquatis difficulty from C* --> B*
- Increased Aquatis items from 12-14 --> 14-16
- Reduced spawn chance of Mantis Shrimps on Aquatis, increased spawn chance of Nutcrackers on Aquatis
- Gave Etern a 0.9x day cycle speed
- Increased Etern items from 26-29 --> 30-35
- Removed Ogopogo from Bozoros and Atlantica
- Lowered Bozoros max power from 18 --> 14
- Increased Sanguine items from 10-14 --> 14-18
- Increased Desolation items from 22-26 --> 26-28
- Setup Thallasic's scrap average values correctly, slightly buffing single-scrap days there
- Raised Cabinet power level from 1 --> 3
- DarkSpringman can no longer be spectated, spawn from Gifts, or from the SDM painting event
- Moons descriptions now include Sapsucker spawn info
- Updated the LoadingTips 
- Added BrutalCompany pack link to readme

# 1.3.6
- Updated some mods
- Added back SpectateDeathCause
- Changed the interior title card visuals slightly
- Fixed some Loading Tips

# 1.3.5
- Updated some mods
- Added Thallasic
- Added missing Dice to Gratar

## 1.3.4
- Updated some mods
- Added LethalError
- Reverted LethalLib version, removed MonoDetour and MonoDetourBepInEx
- Added Slaughterhouse to Sorrow
- Made Slaughterhouse slightly smaller
- Reworked Adamance interiors to now mostly be Mineshaft / Deepcore Mines, with a smaller chance for Slaughterhouse, Grand Armoury and The Dam. Greenhouse is removed.
- Temporarily removed Driftwoods due to buggyness
- Fixed Stormy and Toxic Smog not being blacklisted on the Company
- Disabled Utility Belt due to buggyness
- The SAM now only has a chance (10%) to show up on Embrion
- Increased chance for Vain Shrouds to spawn upon leaving from 10% --> 15%
- Increased chance for Vain Shrouds to grow on current moon from 75% --> 90%
-Reduced amount of weeds needed for Foxes to spawn from 30 --> 25
-  Disabled non-error / fatal logs from PathfindingLib, PathfindingLagFix, LethalSponge, LethalConfig, LethalPerformance, Buyable Shotgun Shells, Oxygen, LethalQuantities, SoftMaskKiller, AdditionalNetworking, Matty's Fixes, ScarletMansion, MoreCounterplay, SmartItemSaving, Buttery Fixes, Casino and Reserved Item Slot Core
- Fixed a Loading Tips typo

## 1.3.3
- Updated all mods
- Added Interior Title Cards, YesFox, SnowyWeeds and BackroomsStillLife
- Reduced Deepcore mines scrap bonus from +6 --> +4
- Increased size of Deepcore mines
- Fixed bird replacement noises being too spammy on the eggs
- Possibly fixed Nethersome's duck carry weight?
- Possibly fixed Nuke carry weight?
- Added Mimic Crates to StarlancerZero
- Added Vain Shrouds to all moons. Weeds have a 10% chance to spawn when you leave a moon, but don't spawn on other moons you arent currently visiting. Upon one spawning, it has a 75% chance to grow if you are still orbiting the moon each time you go in orbit, or a 50% chance if you aren't oribiting the moon. Once at 30, Kidnapper Foxes will begin spawning from the Vain Shrouds on the moon.
- Added the Cabinet to all moons, very rarely on most moons and more common on Mansioney/Lategame moons
- Increased the Quota base increase from 200 --> 300, increased the Quota steepness multiplier from 3.2 --> 3.35. This means earlier quotas should still increase fast, but later quotas shouldn't increase as exponentially so quickly. Will need more testing to fine tune.
- Updated Loading Tips
- Fixed Readme 

## 1.3.2
- Updated some mods
- Added Lethal Nuke, increased carry weight from 50 --> 80, changed min/max value from 120-200 --> 90-150, added to all moons
- Removed SecretLabs and SCP Foundation interior
- Removed Toilheads, SapsuckerDefaultBody and LethalMuseum
- Removed SimpleCompany, FashionableCompany, Morgana3DModel, JigglePhysicsPlugin, Scrapnik Metal Sonic, Doms Basic Suit Colors, Nintendo Hats
- Disabled Cooking mod due to bugs and issues currently
- Added Deepcore Mines, halved the weight of all instances of Mineshaft appearing often and gave the other half to Deepcore Mines, and just added Deepcore Mines with the same weight as Mineshaft on moons where Mineshaft is uncommon
- Gave Deepcore Mines +6 scraps. 
- Added Deepcore Mines to Atlantica and Gratar
- Added Rubber Rooms to Etern
- Added Liminal House to Auralis
- Added Deepcore Mines to Atlantica
- Increased size of Office interior
- Lowered chance of Greenhouse and Slaughterhouse on Adamance slightly, so its now a 1/3 between Greenhouse, Slaughterhouse and one of the Mineshafts
- Decreased chance of crashed ship slightly
- Fixed a small error in the spawn curves for Crates
- Turned off some debug logging
- Updated Loading Tips

## 1.3.1
- Updated some mods
- Added LEDWeatherFix to fix Toxic Smog, and re-enabled the Toxic Smog weather
- Added Punishing Bird scrap to all moons at a low chance
- Increased chance for the Oxyde ship to spawn
- The Oxyde ship is now guaranteed to spawn on Embrion if it hasn't already
- Reduced Wallet price from 12 --> 10, so you can now buy it Quota 1 alongside a Shovel and Lockpicker
- Completely disabled Network Metrics inside NetworkMetricsFix to add more performance
- Disabled terminal "restart" command since it bugs out the lobby
- Updated Loading Tips

## 1.3.0
### General
- Updated more mods
- Removed GiantSpecimens, added the Driftwood Menace in place of the Driftwood Giant
- Swapped Scopophobia (Shy Guy) with the newer mod
- Swapped Symbiosis and NuclearLibrary for HoarderBugsUseItems
- Removed Scp-173
- Removed ReindogAndFriends, and subsequently 1-Up Mushrooms, Mini Nukes and Swag Baby.
- Removed Scallg, Valunarion, Seichi, Gray Apartments, CabIn, Tomb, StarlancerWarehouse
- Removed ShipInventory since we never buy the upgrade
- Removed unnecessary dependencies
- Shortened the Terminal Title Screen text
- Added Lethal Doors Fixed, so the Ship Door and Security Doors are now lethal to players and enemies alike when they slam shut (Experimental change)
- Added NetworkMetricsFix, boosting performance a bit overall, but especially when hosting bigger lobbies
- Added NoLostSignal, so entering Mineshaft caves no longer cutout the monitor feed
- Added FixPlayerName, so users with funky characters showup properly
- Disabled "Unlock doors from inventory" option in GeneralImprovements to prevent keys not being consumed when using Safes
- Fixed the lobby reload crash bug
- Tweaked loading screen colours
- Added LoadingTips and over 500+ tips, specific to our modpack!
- Updated Whiteboard commands
### Interiors
- Split the "Facility" weight in half on all moons it appears on at a decent chance, and gave the other half to Fractured Complex as they are very similar. Moons where Facility is rare are unaffected.
- Added the Greenhouse Interior to Adamance (Replacing Atlantean Citadel), Solace, Asteroid-13, Arcadia, Atlas Abyss, Bozoros, Triskelion, Sorrow, Gloom and StarlancerZero.
- Added Greenhouse and Fractured Complex to Titan, Secret Labs and Embrion
- Made the Greenhouse slightly smaller
- Made Art Gallery "Larger", due to the base Art Gallery being shrunk in size in the update to prevent it being too small now
- Increased Atlantean Citadel Scrap bonus from +2 --> +4
- Gave Greenhouse +4 extra Scrap spawns
- Removed PlayZone from Gorgonzola
- Removed Atlantean Citadel from Adamance and Artifice, added to StarlancerZero, Gratar and Triskelion
- Removed Warehouse from all moons, gave the weights to Storehouse
- Added Liminal Pool to Artifice
- Removed Tomb and CabIn from all moons, doubled the weight for Liminal House on Rend and Dine
### Moons & Outdoor Hazards
- Added Money and all the previous traps back to all moons
- Set the Beartrap spawns rates to similar to before, now with possibly better camouflaging
- Temporarily removed Boomtraps and disabled inside-beartrap spawns until i have configs set for them
- AC Units now spawn at their max no. on each moon rather than a random value between 0 and their max (for now)
- Increased AC unit damage from 15 --> 50 (for now)
- Metal crates no longer have boosted scrap values, and spawn a random number of scraps between 1-4 rather than always 2
- Wooden crates spawn a random number of equipment between 1-3 rather than always 2
- Solace now has a 10% chance for 1 Metal Crate to spawn
- Desolation now has 5 Wooden Crates, 5 Metal Crates, and 10 Metal/Wooden Mimic Crates
- Added the Crane to these moons at the following odds:

> 0% = Solace, Atlantica, Gratar, Desolation, Atlas Abyss, Bozoros, Seichi, Sanguine, Rend, Dine, Secret Labs, Titan and Gloom

> 90% Nothing, 10% 1 = Adamance, Assurance, Experimentation, Aquatis

> 75% Nothing, 25% 1 = Asteroid-13

> 50% Nothing, 50% 1 = Vow, Offense, Triskelion, Artifice

> 50% Nothing, 50% 2 = March, Etern, Auralis

> 50% 1, 50% 2 = Valunarion, Embrion, Arcadia, Pinnacle, Sorrow

> Anywhere from 1-8 = Derelict, IKEA, StarlancerZero

- Set route price to Oxyde to 100 
### Enemies
- Fixed boosted rates of Toilheads / Mantitoils on Adamance and endgame moons to now be rare again
- Eyeless dogs now have a death sound
- Reduced Enforcer ghost shield cooldown from 25s --> 15s
- Increased Enforcer ghost turn speed from 90 --> 100
- Added Ghost Girl to Bozoros
- Redwood Giants are now capped at 1
- Increased Boom Bird min idle time from 15s --> 30s, causing them to spawn clones less frequently.
- Reduced spawn rates of Boom birds globally, especially on early game moons
- Removed Boom Birds from Solace, Desolation, Embrion, Atlantica
- Removed Manticoils, Nemo and Horseshoot crabs from Desolation
- Removed Manticoils, Roaming Locusts and Giant Sapsuckers from Embrion
- Removed Driftwoods from Oxyde due to their tendancy to ignore the blacklist and kill all enemies on sight
- Nancy uses the same spawn curve as Scp-999 (0.3x at start of day, up to 1x by end of day), and takes half of 999's Weight on Facility-themed moons. Nancy does not spawn on most Mansion moons, has a higher chance to spawn on Embrion, and can spawn rarely on endgame moons
- Rabbit Magicians no longer dropoff their spawn curve at the end of the day, and mostly match the spawn rates of Ghost Girl across moons. They have a higher chance to spawn on Solace and Bozoros.
- Added Peacekeepers on most moons with similar spawn chances to Nutcrackers, and halved HP from 50 --> 25
- Added Cutieflies on most Desert and Forested moons
- Added Monarch very rarely to most Desert and Forested moons
- Added Mistress on most moons with similar spawn chances to Ghost Girls. They have a higher chance to spawn on Solace and Atlas Abyss.
- Gave Guardsmen a power level of 1
- Added Guardsmen at a very low chance to Experimentation, Derelict, Adamance, Valunarion, Titan, Artifice, Embrion, Gloom and Secret Labs
- Added Cactus Budling onto Desert moons commonly, whilst on a few other moons more rarely, and their spawn curve no longer drops off so harshly towards the end of the day
- Added Mistress, Rabbit Magician, Nancy, Peacekeeper, Snail Cats and DarkSpringman to SDM Painting Events and Gifts
- Added Cactus Budling, Monarch, Guardsman and Driftwood Menace to Gifts
- Disabled spectating of Mistress and Manor Lords
- Enabled Voice mimicking for Mistress and Rabbit Magician
- Peacekeepers can setoff Big Berthas and take damage from stray turret bullets
- All new outside enemies are affected by all traps
- Increased Uncommon enemy remains (Modded monsters with 2 Power Level) scrap value from 30-40 --> 70-80 (Namely for Peacekeeper)
- Reduced Ultra Rare enemy remains (Modded monsters with 3 Power Level) scrap value from 150-100 --> 120-90 (Namely for Monarch) 
### Scraps / Store Items
- Lowered OxyBoost price from 100 --> 75
- Made Peepo Can, KingRigo, Steve Le Dice and CodeRebirth Dice conductive
- Halved CodeRebirth Dice, Laptop, Toolbox, Brrreaker, Peepo Can, Ceasefire and Toma Hop Min/Max Value
- Increased Ceasefire weight from 80 --> 100
- Added Shy Guy Painting, CodeRebirth Dice, Steve Le Dice, Marrow Splitter, Toma Hop, Oxyde Tablet, Haemoglobin Tablet, Shockwave Assembly Parts, 999 Jar, Xui and KingRigo to all moons. Made the Assembly parts and Tablets more common on Asteroid-13, Embrion, Bozoros and StarlancerZero. Made 999 Jar more common on Asteroid-13, Embrion, Bozoros and Secret Labs.
- Added Brrreaker, Mole Digger, Remote Detonator, Nitroglycerin Crate, Wallets, Shockwave Assembly Parts (And all other Gal parts), 999 Jar, Code Rebirth Die and Steve Le Dice to Wooden Crates, and disabled from Metal Crates
- Made Rubber roll unconductive
- Added Rubber roll to Gratar, Etern, Atlantica and Asteroid-13
- Changed Snailcat value range from 35-55 --> 1-120, making it a Zed-dog like item, and added to all moons
- Increased Fake Snailcait value from just 1 --> 1-16
- Added Wallets, Lifeform Analyser, FogHorn, Guardsman Phone, InfiniKey, Stoptime Watch, CodeRebirth Die and Steve Le Dice to Reserved Utility Slot
- Added Brrreaker, Toma Hop, Mole Digger, Rail Slugger, Oxidizer and Marrow Splitter to Reserved Weapon Slot
- Added WalkieYellie to Reserved Walkie Slot
- Made Shy Guy Painting a 100% chance to spawn a Shy Guy
### Weather
- Enabled up to 2 Tornadoes to spawn at once
- Disabled Toxic Smog weather as it is broken
- Disabled Blackout + Solar Flare on Arcadia
- Lowered the value of Meteor Shards since they are now affected by the weather multiplier
### Coins
These are the following chances for enemies to drop coins on death, used in the Oxyde store. Note some enemies are unkillable, they just have values as a failsafe or for special circumstances. Enemies only drop coins if its "player" damage.

> 100% - Manor Lord, Earth Leviathan, Peacekeeper

> 80% - Maneater

> 75% - Sapsucker

> 50% - Jester, Slime, Barber, Coilhead

> 40% - Forest Giant, Redwood Titan, Spore Lizard

> 30% - Old Bird, Bracken, Monarch

> 25% - Driftwood Giant, Nutcracker

> 15% - Enforcer Ghost, Bagpipe Ghost, Thumper, Spider, Eyeless Dog, BellCrab

> 10% - Butler, Maid, Manticoil

> 5% - Cactus Giant, Nemo

> 3% - Scrap-E, Masked

> 2% Lootbug, Baboon Hawk

> 1% - Peeper, Tulip Snake, Snare Flea, Boom Bird


## 1.2.0
- Updated all mods to latest for v70+ support
- As a result of the updates, EnhancedRadarBooster now works with BioDiversity Boom Birds, meaning you can once again teleport the Radar Booster back to the ship, as well as teleport to it via Inverse etc.
- Disabled EnhancedLockpicker since it broke in the new update
- Removed Men Stalker
- Added RadarEdits, DoorlessStorage and SoftMaskKiller to fix issues introduced in the new update
- Removed Touchscreen
- Swapped MeteorShowerChance for RNGConfigurator
- Added LethalMuseum, though disabled it for now due to issues it has
- Added DoorBreach back, so now locked doors can be blown open via Shotguns, Landmine explosions and Stray turret fire
- Added EasyQuota for Quota configuration
- Added PlayZone interior to Bozoros at a high chance, Gorgonzola / IKEA / Scallg at a fair chance, and Titan, Embrion, SecretLabs, Solace, Derelict, Valunarion, Artifice and Etern at a low chance
- Dramatically reduced the size of PlayZone, added +2 scraps spawns to it
- Added Giant Sapsucker to Gifts, and allowed it to be spectated
- Added Giant Sapsucker to Vow, March, Adamance, Solace, Aquatis, Gratar, Sanguine, Etern, Sorrow, Atlantica, Scallg (Increased cap to 2), Gloom, Seichi, Arcadia, Artifice, IKEA and Pinnacle
- Added Giant Sapsucker uncommonly to Experimentation, Assurance, Offense, Bozoros, Valunarion, Rend, Dine, Derelict, Auralis (Increased cap to 2), Embrion (Rare)
- Removed Surfaced Die from Metal Crates, as all other dice are blacklisted
- Added the Gambler dice back to all moons now that its fixed
- Increased Shy Guy trigger time from 5s --> 15s (The delay between him first being seen, and him begin chasing)
- Removed weather from the Company
- Increased the LobbyControl JoinQueue timeout threshold again
- Made the Museum interior smaller
- Whiteboard now explicitly states that the bioscan command costs credits, as well as added "Worktable" and "Workbench" to it
- Reduced Hacking Tool cost from 30 --> 10
- Reduced Aloe slap damage from 45 --> 25 (Still seems to instakill once properly aggro'd though)
- Increased starting quota from 130 --> 200
- Decreased quota steepness value from 4 --> 3.2 (Resulting in a more steep quota increase)
- Reduced Toxic Smog value from +30% --> +10% since the gas clouds currently fail to spawn in
- Increased Dog Teeth sell value from 70-80 --> 100-110 since they can no longer be cheesed through the ship door
- Increased Gorgonzola items from 10-16 --> 12-16
- Removed RollingGiant Debug keybinds
- Hopefully removed Log spam from Arachnophilia
- Increased Sell counter item limit to 200

## 1.1.1
- Disabled LethalPerformance entrance caching to prevent errors with the Tomb interior
- Facility doors when slammed no longer kill enemies
- Removed vertical offset from the Gambler dice since it doesn't seem to work regardless

## 1.1.0
- Updated Dam interior, so now Spray Paint works on it correctly
- Version bump to keep it consistent, should have been v1.1.0 last time instead of v1.0.5 whoops

## 1.0.5
### General
- Updated some mods
- Added LoadingScreen and a custom icon for it
- Added AnnounceMoonAndWeatherChange and AudibleHydraulics
- Removed Vehicle Hanger as it was unfinished and will likely take a while on updates
- Removed Synthesis, Added Gratar and Etern
- Added The Dam interior
- Added Cute Sakuya Model by Pips
- Re-enabled ButteryFixes Hive price fix. Didn't realise that vanilla hives do scale their value based on distance to the ship, its just bugged, so this change fixes the behaviour. This might still nerf beehives on average though.
- Butler Knives now showup on a scan like Shotguns do for Nutcrackers, and scan can be used when in orbit to list all items in the ship
### Weather
- The first day will now have a random weather seed
- Increased Snowfall value from +25% --> +30%
- Increased Flooded value from +30% --> +35%
- Increased Blizzard value from +40% --> +45%
### Moons
- Increased Solace Difficulty from D --> C
- Reduced Atlas Abyss items from 20-24 --> 18-22
- Increased minimum items on Gorgonzola from 8 --> 10
- Reduced Atlantica outside power from 15 --> 10
### Interiors
- Moved Synthesis interiors to Gratar (Tower + Office, with a small chance of Dam)
- Made Etern 54% Toy Store, 18% Tomb, 9% Tower, 9% SCP, and 9% Office
- Increased Gothic Monastery chance on Solace
- Added Gothic Monastery to Dine, made Toy Store much less common there
- Increased Warehouse chance on Experimentation
- Made the Art Gallery and Rubber Rooms smaller
- Added the Dam to Derelict, Aquatis, Offense, Embrion, Titan, SecretLabs, Asteroid-13, Sorrow, Triskelion, Arcadia, Gratar and Valunarion
- Added Facility and Dam to a low chance on Vow, made the Liminal Pools there even rarer
- Swapped the 10% Tower chance on March to Dam
- Added SCP interior to Sorrow, Etern, Derelict and Asteroid-13
- The following interiors now spawn extra scraps:
> Mansion (+2, no Apparatus)

> Warehouse (+2, Dark, Spray Paint doesn't work)

> Dam (+4, Claustrophobic, Spray Paint doesn't work, parkour and things that kill you)

> Tower (+4, no Apparatus, large interior)

> Backrooms (+4, no Apparatus, 1-way main)

> Gothic Monastery (+2, no Apparatus)

> Liminal Pools (+2, Water slows you down, potentially 1-way Fire exit)

> Grand Armoury (+2, lots of traps near the sides, Fire exits are 1-way once Apparatus is taken)

> Cabin (+2, no Apparatus)

> Rubber Rooms (+8, multiple gimmicks that can kill you or get you lost, deadly apparatus room that traps you)

> Toy Store (+2, lots of traps, Cake is pointless, this will likely be undone once Cake is buffed)

> Art Gallery (+6, lots of traps, Apparatus might be time-sensitive for clients)

> Atlantean Citadel (+2, rather dark, Both Apparatus require special keys, taking Apparatus floods the interior)

### Upgrades and Equipment
- Reduced cost of Potato + Carrot planter pots from 300 --> 200
- Fixed OxyBoost not working in Reserved Utility Slot
- Fixed Oxygen going down on Secret Labs and Atlas Abyss
- Fixed Oxygen so it now increases on Green Planets slowly when outside
- Oxygen no longer decreases from fear
- Reduced Oxygen damage when out of Oxygen. Note you still die instantly if you run out and go underwater
- Increased Zap-gun Battery from 22 --> 40, and made the tutorial on how to use it showup more
### Scraps
- Disabled Roaming Scrap + 1-Up Mushroom quicktime events
- Added Nethersome's Duck back to all moons
- Removed Blahuce from moons without Bruce, added on moons with Bruce
- You can now get Dungeon keys in Wooden Crates
- You can no longer get The Cirnonium Spear from Metal Crates
- Dungeon keys now work in the Utility slot
- Halved the min/max value of the Chainsaw scrap
- Big Shion plush now attracts lightning
### Misc
- Disabled LethalSponge Volumetric Compensation due to a conflict with Buttery Fixes
### Enemies
- Added a new creature, the Men Stalker
- Lockers no longer become super rare towards the end of the day, now only becoming slightly more rare
- Inside Rolling Giants no longer have a boosted spawn rate early in the day, now being consistent across the day like Coilheads
- Daytime and Outside (Nighttime) rolling giants only have 1/2 the spawn chance early on, and peak at 1x near the end of the morning/night
- Bagpipe Ghosts effectively have their chance to spawn doubled
- Harp Ghosts now have a consistent spawn rate across most of the day, dropping down to 20% of its spawn rate during the last 1/10 of the day to avoid scenarios where its too tricky to kill in time
- Horseshoot crabs now have a consistent spawn rate across the morning
- Driftwood Giants no longer lose their spawn rate at the end of the day, now being slightly less common early in the day and having a normal spawn rate for the rest of the night
- Barbers have their spawn chance inverted, so now they are at 75% spawn rate at the start of the day, and gradually reach 100% spawn rate at the end of the day
- 173 (Peanut) has its spawn chance inverted, so now they are at 100% spawn rate at the start of the day, and gradually reach 50% spawn rate at the end of the day
- Increased Aloe spawn chance throughout the day
- Increased 999 Power Level from 0 --> 0.5
- Reduced 999 spawn rate at the start of the day to 33%, gradually rising up to 100% by the end of the day
- Reduced Power Level of Blue Lobster from 2 --> 0.5
- Reduced Power Level of Spore Lizards, Boombas and Nemos from 1 --> 0.5
- Reduced Power Level of Ethereal Enforcers from 2.5 --> 1
- Increased spawn cap of Barbers from 1 --> 3
- Increased spawn cap of Lockers from 4 --> 8
- Reduced Aloe stalking max speed from 20 --> 15, and stalking acceleration from 75 --> 50
- Boom Birds can no longer mess with Walkies to avoid a walkie desync issue
- Reduced Ghost Codes signal translator chance weight from 45 --> 20
- Maneaters now open doors very fast when enraged
- Increased Maneater HP from 5 --> 8
- Jimothy can now be brielfy stunned by stray Turret Fire
- Added Ogopogo to Bozoros, Sorrow and Atlantica
- Reduced Ogopogo attack distance from 30 --> 20
- Reduced Ogopogo lose range from 70 --> 60
- Reduced Ogopogo spawn chance on Vow, March and Aquatis
- Made the Forest moon / Derelict / Arcadia outside Bracken much rarer
- Forest Keepers can no longer spawn on Aquatis
- Worms can now surface on more types of Surfaces
- Worms now leave Quicksand where they emerge/land
- Increased minimum health required for Bruce to chase from 80 --> 99, and increased range Bruce can smell a player in this threshold from 25 --> 30
- Increased Redwood ship padding from 10 --> 30, meaning it will generally not come as close to the ship 

## 1.0.4
- Updated PathfindingLib, StarlancerAIFix, ScienceBird Tweaks, ModelReplacementAPI and ScannableCodes
- Added Moon Day Speed Multiplier Patcher
- Removed JesterStompShake due to screen shaking even when the Jester isn't popped yet
- Removed DissonanceVoiceSettings
- Increased Dine item count from 30-38 --> 34-38, and increased Risk level from A+ --> S-
- Added Manticoils and Boom Birds to Rend, lowered chance of Redwood Giants
- Made the Museum, Rubber Rooms, Atlantean Citadel, Red Apartments and Gray Apartments interiors smaller
- Lowered SDM Foyer Main Path min/max length from 4-5 --> 3-4
- Lowered SDM Basement Main Path min/max length from 6-7 --> 4-5
- Disabled Rubber Rooms jumpscare stuff
- Decreased day speed multiplier for Pinnacle, Auralis, Gloom, Artifice, StarlancerZero from 1 --> 0.75 (+25% extra time on the moon)
- Decreased day speed multiplier for Dine, Titan, SecretLabs, Sorrow and Atlantica from 1 --> 0.9 (+10% exta time on the moon)
- Removed Candy from Bozoros scrap list, generally buffing the quality of scrap overall
- Decreased Mini Nuke chance to explode from 5% --> 2%
- Increased Mini Nuke activation check timer from 10s --> 30s (A random value between 0 and this value is pulled to see how long to wait before rolling the 2% chance for it to explode)
- Added Zap-Gun to reserved utility slot (again)
- Masked can no longer be spectated
- Butler Bees can no longer escape/enter the facility
- Reduced log spam from Casino
- The Ship's floodlight now rotates by default
- Added suitable Wesley moons to Heatwave + Dust Clouds whitelist
- Added suitable Wesley moons to Snowfall/Blizzard blacklist
- Set the mansion window visuals for Wesley's moons
- Blacklisted most weathers from Galetry
- Increased the amount of dropship items + items you can sell at once from 24 --> 48
- Tweaked some LethalPerformance settings 

## 1.0.3
- Updated JetpackFixes, WeedkillerFixes, MeleeFixes, and ScienceBird Tweaks
- Added KickWithoutBan
- Added SafeSoloScrap
- Added Slenderman Pages to Desolation
- Set Easter Eggs to only explode when thrown (25% chance)
- Enabled Blacklsited Animators for ScienceBird's Blackout
- Added links to other packs in Readme

## 1.0.2
- Fixed up Readme
- Updated ingame references to new modpack name
- Removed DoorBreach, which will be added back once the bug with it is fixed
- Disabled scraps with 0 value staying on the ship after wipe

## 1.0.1
- Updated Gray Apartments and Emergency Dice
- Removed Nethersome's Rubber Duck from all scrap pools due to weight issue
- Deep-Fried Reimu Fumo now has a very random value like the Duck did
- Starting credits are now always 60, regardless of lobby size
- Added some more Ghost Girl signal translator messages
- Increased Secret Labs items from 20-35 --> 26-38
- Decreased Sanguine items from 14-19 --> 10-14
- Decreased Sanguine Max Metal/Wooden Crate count from 3 --> 1
- Decreased SDM Loot Room item count from 2-3 --> 1-3
- Decreased Eyeless Dog Teeth value from 70-90 --> 60-80
- Decreased Maneater Body value from 100-120 --> 90-100
- Decreased Barber Body value from 150-200 --> 80-90
- Decreased Old Bird Body value from 250-300 --> 80-90
- Enabled Lobby Control join queue once again, people with long load times should make sure EVERYONE goes into the LobbyControl config --> JoinQueue --> "Enabled" and turn it off
- Removed Imperium, LetsGoDeeper
- Updated Readme 

## 1.0.0
- Initial release!! Hiii

</details>

***

### Challenge
[![Testudination - Challenge](https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationChallenge-1.0.0.png.128x128_q95.png)](https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationChallenge/)

This modpack alters the difficulty to be slightly higher than the normal pack. In summary, weather is more unpredictable and deadly, quotas scale faster and punishments for death are more severe, some upgrade prices are increased, you can no longer speak through enemies when spectating, and several QoL mods are removed. Also, silly model replacement suits are replaced with more vanilla-friendly ones.

***

### Hardcore
[![Testudination - Hardcore](https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationHardcore-1.0.0.png.128x128_q95.png)](https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationHardcore/)

A much harder version than the normal modpack. Any unrecovered bodies increase the quota dramatically (+200% increase for all bodies not being collected), effectively meaning a wipe will end a run. Even recovered bodies still result in lots of credits being lost. SafeSoloScrap is also removed, which means solo players do not keep scrap from previous days, making it like vanilla, meaning a single death is usually the end of a run.

***

### Casual
<a href="https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationCasual/" target="_blank"> <img src="https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationCasual-1.0.3.png" alt="Testudination - Casual" width="128"> </a>

A more easy, laidback but slightly chaotic version of the modpack. Credits aren't lost on death, there is a Casino at the company to gamble with, and chaotic elements like gifts spawning enemies and players turning into masked on death happen much more. It's ideal for players that want to maximise silly and funny stuff happening over balance, ideal for short-term play. BrutalCompany is also present for this reason.

***

## Alternate Gamemode packs
These packs fundamentally alter the focus of the gameplay away from a vanilla, to offer a unique experience.

### Ironman
[![Testudination - Ironman](https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationIronman-1.0.0.png.128x128_q95.png)](https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationIronman/)

In this pack, moons are paired together, and each quota you progress through 1 pair of moons at a time, starting with Experimentation + Vow. Unlike a normal Ironman in which you either visit a new moon each day or quota, in this one moons are paired so that you still have some amount of decision making to do, which plays nicely with different weather modifiers. To play the pack as intended, you must start on Experimenation/Vow, only visit those 2 moons for that quota, then sell at the end of the quota, then move to the next pair and repeat and see if you can make it to the final pair.

***

### Roguelike
<a href="https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationRoguelike/" target="_blank"> <img src="https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationRoguelike-1.0.0.png" alt="Testudination - Roguelike" width="128"> </a>

This pack adds LGU (LategameUpgrades) and limits the moon selection to just a few, with more moons being unlocked as you play. It has more randomness and a stronger sense of progression than the Normal pack, since you obtain permanent stat upgrades and unlock more moons.

***

### Speedrun
<a href="https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationSpeedrun/" target="_blank"> <img src="https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationSpeedrun-1.0.0.png" alt="Testudination - Speedrun" width="128"> </a>

In this pack, most mechanics are sped up. Days are much shorter, quotas are shorter, and player movement speed and related cooldowns are buffed. Besides this, Majora Moon is notably buffed (as its a weather where the gimmick is focused around speedrunning it), where it occurs more often and the item values are buffed.

***

### Labyrinths
<a href="https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationLabyrinths/" target="_blank"> <img src="https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationLabyrinths-1.0.0.png" alt="Testudination - Labyrinths" width="128"> </a>

This pack is one of the most experimental i have made. Namely, days are much longer and interiors are much much larger, making each trip to a moon about navigating a huge interior. This when paired with the fact you can only enter through main and only leave through fire exits, means there is a heavy focus on exploration and navigation. To compensate, the amount+value of the loot is boosted, several pieces of gear like Spray Paint slots are unlocked from the beginning, and quotas start off just being 1 day.

## Curated Packs
These are special versions of the modpack created for other user's, often streamers with their own specific customisations and changes.

[![Testudination - SilhyEd](https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationSilhyEd-1.0.0.png.128x128_q95.png)](https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationSilhyEd/)

A special version made for the [Streamer Silhy!](https://www.twitch.tv/silhygames). Using the main pack as a basis, all that's altered currently is the cosmetics.

***

## Discontinued Packs
These are older versions of the modpack no longer being maintained and updated.

[![Testudination - Party](https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationParty-1.0.0.png.128x128_q95.png)](https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationParty/)

A pack that lowers the difficulty and adds more chaos. Most aspects of it were merged into the Casual pack alongside the BrutalCompany pack.

***

[![Testudination - Brutal Company](https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationBC-1.0.0.png.128x128_q95.png)](https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationBC/)

A pack that just adds BrutalCompanyMinusExtraReborn into the mix. It was merged with the Party pack to create the Casual pack.

***

[![Testudination - Vanilla+](https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationVanillaPlus-1.0.0.png.128x128_q95.png)](https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationVanillaPlus/)

A lazy attempt at a Vanilla+ pack, by taking the main pack and just removing some content without rebalancing the spawn weights to reduce the amount of variety a vanilla-only player could be overwhelmed with. Overall, i now feel the main pack shouldn't be too overwhelming, especially when abiding by the accurate difficulty level given to moons.

***

[![Testudination - Journeys](https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationJourneys-1.0.0.png.128x128_q95.png)](https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationJourneys/)

An attempt at making WesleysJourney work with the modpack, by removing all other moons, removing some other enemies, and trying to balance spawn weights for his moons.

***

### DemeOrin Edition
[![Testudination - DemeEd](https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-TestudinationDemeEd-1.0.0.png.128x128_q95.png)](https://thunderstore.io/c/lethal-company/p/ZetaArcade/TestudinationDemeEd/)

A special version made for the [Streamer DemeOrin!](https://www.twitch.tv/demeorin). Using the casual pack as a basis, the difficulty is lowered even further and unnecessary cosmetics are removed.

***

### VersionNine
[![Testudination - VersionNine](https://gcdn.thunderstore.io/live/repository/icons/ZetaArcade-Testudinationv9-1.0.0.png.128x128_q95.png)](https://thunderstore.io/c/lethal-company/p/ZetaArcade/Testudinationv9/)

Using VersionNine (A mod that replicates how Lethal Company used to be in the v9 alpha release), this pack has a huge difference in feel to the main pack and most modpacks in general. In v9, many basegame mechanics are altered to give an emphasis on speed. Whereas in vanilla speed only matters in terms of looting as much as possible before enemies spawn, in v9 quotas are calculated on a per-hour basis rather than 3 flat days, meaning you can visit many more than 3 moons in one quota if you're fast enough. Moons then operate on different timezones simultaneously, creating a lot of strategy in the timing and order of moons you visit. Suddenly, keys are much more useful for letting you bypass locked doors instantly, and doors can be manually lockpicked by hand at the cost of taking a really long time. The buying rate at the company is also random and fluctuates every hour, encouraging leaving early to try and sell at the best time. Overselling past quota results in a punishment of the next quota being much higher, and the earlier in the quota you sell the more "overtime" bonus you get, making the name of the mechanic make much more sense.

***