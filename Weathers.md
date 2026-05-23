# Weather Basics

Here is the format for each weather table, and what each value means
| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | The name of the weather + Icon. |
| Mod:  | What mod it comes from, or if it is from vanilla. |
| Danger Level:  | A very rough, quick assessment of how dangerous the weather is  |
| Danger Level Modifier: | How much this weather adds to the current difficulty rating (letter) seen in the terminal. The letter is determined by a numerical value, and any weather present can increase the letter or symbol placed after it. A whole number denotes a the letter (E.g. 0 = F, 1 = E etc.) , and the decimal determines the appendix (5.0 = A-, 5.5 = A, 5.7 = A+, 5.9 = A*). |
| Scrap Value:  | What the value of scraps are multiplied by when found on this weather, or if the amount of scraps is modified.  |
| Category:  | What type of weather it is. Weathers can be either be "Clear", "Wet", "Hot", "Cold", or "Random Events". In most cases, after each moon trip, Weather has a 70% chance to change to another of the same category (E.g. Snowfall --> Blizzard, so a Cold Weather to another Cold Weather), and a 25% chance to change to a new Category (E.g. Snowfall --> Rainy, so a Cold Weather to a Wet Weather). Random Events are the exception, where it is a 5% chance at anytime to change to a Random Event Weather, and from there it is a 50-50 chance to either be another Random Event or go back to being Clear. Clear Category Weathers can change to any other Category (Hot, Cold or Wet), but Hot + Cold can only turn into Wet, and Wet can only turn back to Clear. |
| Primary weather of Category?  | If true, that means whenever a Weather swaps to this Category, this Weather will always be the first one chosen. For example, if we have Heatwave (A Hot Weather) and roll the 25% chance to change to a Wet Weather, Rainy will be chosen as it is the Primary Weather of the Wet Weathers. After that, other Wet Weathers can roll, such as Stormy. Because of this, you can never roll Heatwave --> Stormy for example, it would have to go Heatwave --> Rainy --> Stormy|
| Special Weather Type:  | If it is a Combined or Progressing Weather. If it is a combined weather, it means multiple other weather effects are present at the same time. If it is a progressing weather, it means the weather is a combo of weathers that changes over the course of the day. Otherwise, it is just a Normal weather. |
| Moon Filter:  | What moons the weather can/can't appear on.  |
| World Effects:  | What the Weather actually does to the world. |
| Enemy Spawn Effects:  | How Enemy spawns are affected by the Weather.  |
| Scrap Spawn Effects:  | How Scrap spawns are affected by the Weather. |
| Interior Spawn Effects:  | How Interior spawns are affected by the Weather.  |
| Strategy:  | My own analysis of how best to play around and utilize the Weather to make as much profit as possible and avoid danger. |
| Images:  | Associated images of the Weather. |

Here is a diagram showing the Weather Categories, and how Weather progresses between them: 
<img width="1016" height="787" alt="NewWeather drawio" src="https://github.com/user-attachments/assets/fae5aa44-405e-4003-8a46-eadd9944fddd" />

Key Notes: 
- Not all weathers are weighted equally in each category. Generally speaking, deadlier/extreme weathers are rarer in each category, whereas more mild ones are more common. 
- Some weathers shift the odds in favour of others more in that category, such as Majora Moon having a higher chance of being followed up on by Meteor Shower than anything else in that category
- Since some moons blacklist certain weathers, the odds are not adjusted automatically, which can lead to some inaccuracies. For example, Snowy Moons do not support "Hot" weathers, and so really the odds on "Clear" weather becoming either "Cold" or "Wet" is higher than average, as the "Hot" weathers are removed from the pool.  The percentages shown above are only accurate if the moon supports all the weathers shown.
- Similarly, it should be noted that if the "Primary" weather of a Category is blacklisted from a moon, then in effect every other weather in that Category will also not spawn, since they require the Primary to spawn there first. For example, if Snowfall is blacklisted on a moon, then as a result Blizzard can never spawn there, regardless of if it is blacklisted or not.
- Since some weathers can inject certain interiors, and those interiors themselves can come with their own scrap/enemy multipliers, the true multipliers for some weathers may be understated. For example, Hallowed increases the chances of spooky enemies, but also adds more spooky interiors to moons, which in of themselves add a multiplier for spooky enemies, so their spawn rate will be even higher.
- When it comes to combined/progressing weathers, the "Strategy" section will focus more on the (if there is any at all) synergies that exist between the weathers, rather than breaking down the full strategy of each weather that is included. Refer the individual weather sections for more details on how to tackle specific weathers, and then combine that knowledge for the combined/progressing weathers.
- Most weathers only add a decimal value to the moon's difficulty rating, but combined/progressing weathers work a little different. They use the following formula: `DifficultyLevel = A + B + (0.15 x C)`, where `A` is the current moon's base difficulty rating converted into a number, `B` is the highest risk level found out of all the present combined/progressing weathers on that moon, and C is the amount of unique weathers present in the combined (Excluding Clear, Cloudy and NightShift) For example, on Experimentation where the difficulty level is E (1), and the current weather is Stormy + Rainy (Where Stormy = 0.6, Rainy = 0.1), that means the formula would read as: `DifficultyLevel = 1 + 0.6 + (0.15 x 2)`, meaning the new difficulty level would be `1.9` = E* . Furthermore, since this value doesn't take into consideration many factors such as how well the weathers synergise together, the moon's terrain etc., the difficulty level is suffixed with an `?` to indicate it's potential inaccuracy.

***

# Clear Weathers
The initial starting weathers for most moons. On average they are very mild in effect, and can progress into any of the other types.

<details>
<summary><img src="ClearIcon.png" width="24" align="left">None</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | None <br> <img src="ClearIcon.png" width="32" align="middle"> <br> |
| Mod:  | Vanilla  |
| Danger Level:  | None  |
| Danger Level Modifier: | 0 |
| Scrap Value:  | 1x  |
| Category:  | Clear |
| Primary weather of Category?  | Yes |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Maritopia |
| World Effects:  | N/A |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A|
| Strategy:  | The default weather. No conditions are in effect, but is also the least profitable weather as a result. |
| Images:  | Clear Weather. <br> <img src="WeatherScreenshots/ClearWeather.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left">Foggy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy <br> <img src="FoggyIcon.png" width="32" align="middle"> <br> |
| Mod:  | Vanilla  |
| Danger Level:  | Low  |
| Danger Level Modifier: | 0.2 |
| Scrap Value:  | 1.3x  |
| Category:  | Clear |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Arcadia |
| World Effects:  | Fog covers the landscape, impairing vision of players and slightly that of enemies. A minor fog appears indoors as well. |
| Enemy Spawn Effects:  | The following enemies get a 1.1x spawn Multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy, Locker  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Fog should be avoided as much as possible on moons that players are unfamiliar with the layout of unless they have a map open or else it is very easy to get lost, wasting time and increasing the chance of falling into danger or into enemies. Fog multiplies the danger from outside enemies, bees, quicksand etc. as you have less time to react to them. Fog does not fully impair the vision of enemies like Giants, making it more in the enemies' favour. Fog is less impactful on smaller moons due to less distance needed to travel in the fog. a Foghorn item can be bought from the store on Oxyde, which clears all the fog as well. |
| Images:  | Foggy Weather, with a thick fog covering the landscape <br> <img src="WeatherScreenshots/FoggyWeather.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="CloudyIcon.png" width="24" align="left">Cloudy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Cloudy <br> <img src="CloudyIcon.png" width="32" align="middle"> <br> |
| Mod:  | MrovWeathers  |
| Danger Level:  | None  |
| Danger Level Modifier: | 0 |
| Scrap Value:  | 1.75x, but scrap has a x0.5 Spawn multiplier  |
| Category:  | Clear |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Asteroid-13, Atlas Abyss, or Maritopia |
| World Effects:  | The skybox outside is slightly darker |
| Enemy Spawn Effects:  | Circuit Bees and Sapsuckers have a x0.5 spawn multiplier  |
| Scrap Spawn Effects:  | Only half the scrap as normal spawns in, but it has close to double the value. |
| Interior Spawn Effects:  | N/A|
| Strategy:  | Cloudy acts as an alternative Clear, where less scrap spawns but the scrap has boosted value. A key piece of information with this is that some things receive the value boost but don't have their "spawn rate" affected, such as the Apparatus, Enemy Bodies, and items from Crates/Safes. Due to this, the focus on Cloudy is to take advantage of as many of these additional mechanics as possible to make a lot of profit. The downside of Cloudy is the odds on finding unique scraps (Such as Weapons, Dice etc.) is lower, and even if you do find one you're more likely to just sell it due to the high value anyways. Losing access to sections of the interior, such as from locked doors, is especially bad in this weather as there is a fair chance most of the loot will spawn past these barriers. |
| Images:  | Cloudy Weather. The skybox is slightly darker. <br> <img src="WeatherScreenshots/CloudyWeather.jpg" width="720"> <br> |

</details>
<details>
<summary>(Special Weathers)</summary>
<details>
<summary><img src="FoggyIcon.png" width="24" align="left">Light Fog</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | None <br> <img src="FoggyIcon.png" width="32" align="middle"> <br> |
| Mod:  | Vanilla  |
| Danger Level:  | Very Low |
| Danger Level Modifier: | 0.35 |
| Scrap Value:  | 1.1x  |
| Category:  | Clear |
| Primary weather of Category?  | No |
| Special Weather Type:  | Progressing |
| Moon Filter:  | Cannot appear on Arcadia |
| World Effects:  | Periodically, fog covers the landscape, impairing vision of players and slightly that of enemies. A minor fog appears indoors as well. This effect will toggle on/off throughout the day. |
| Enemy Spawn Effects:  | The following enemies get a 1.1x spawn Multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy, Locker |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A|
| Strategy:  | Largely the same as Foggy, the only difference is the fog only exists periodically, making it easier to navigate and reveal threats. However, the enemy spawns are not affected at all. |

</details>
</details>

***

# Wet Weathers

<details>
<summary><img src="RainyIcon.png" width="24" align="left">Rainy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Rainy <br> <img src="RainyIcon.png" width="32" align="middle"> <br> |
| Mod:  | Vanilla |
| Danger Level:  | Very Low |
| Danger Level Modifier: | 0.1 |
| Scrap Value:  | 1.1x  |
| Category:  | Wet |
| Primary weather of Category?  | Yes |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Asteroid-13, Arcadia, Atlas Abyss, Secret Labs or Gloom |
| World Effects:  | Adds a random number of quicksand puddles outside, which slow and eventually suffocate players caught in them. Also effects some enemies, though at a much slower pace. |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Check the floor and make a mental note of quicksand spots for later. Avoid going off cliffs blindly or taking risky jumps, Horseshoot crabs etc. Whilst some enemies (typically small and medium sized killable-enemies) are slowed and eventually killed by Quicksand, it takes half a minute to kill them, making baiting them into the killzone for long enough rather tricky and situational. Instead, Quicksand can be better utilized to just slow enemies for making an escape. Whilst normally a minor effect, some moons that feature key chokepoints to get into Main/Fire Exits (such as requiring specific ladders or passes) can be much harder if the Quicksand spawns in an unlucky spot. |
| Images:  | Rainy Weather <br> <img src="WeatherScreenshots/RainyWeather.jpg" width="720"> <br> A puddle of brown Quicksand, spawned by the rain. <br> <img src="WeatherScreenshots/RainyWeather1.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="FloodedIcon.png" width="24" align="left">Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Flooded <br> <img src="FloodedIcon.png" width="32" align="middle"> <br> |
| Mod:  | Vanilla |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.7 |
| Scrap Value:  | 1.35x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Asteroid-13, Gratar, Maritopia, Embrion, Arcadia, Atlas Abyss, Rend, Pinnacle, Secret Labs, Kast, Gloom or Sanguine |
| World Effects:  | Water will rise up from a set starting height to a set ending height by the end of the day, varying between moons. On some moons, this will be inverted, and the water will start high and go DOWN to a set height (Inverse Flooded). Water slows down players and eventually drowns them if they are submerged for too long. Players cannot swim. Splashing around in the water generates noise. Enemies are completely unaffected. |
| Enemy Spawn Effects:  | No Bees or nighttime Baboon Hawks spawn, more Blue Lobsters are injected indoors, and the following enemies have a 2x spawn multiplier: Bruce, Mantis Shrimps, Nemos, Ducks, Blue Lobsters |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy: Flooded is generally a very impactful weather since it slows down players and makes them much more vulnerable to enemies outside, incentivising looting as quickly as possible. Some fire exits or routes may even begin already submerged depending on the moon. In the case of reverse flooding, this changes so that waiting until the water goes down makes life easier, at the cost of giving more time for enemies to spawn and less time to loot indoors. Obviously routes on high ground should be kept clear and utilized as much as possible. Bees and other loot outside should be collected before they get submerged. Thanks to the Oxygen system, players can push through underwater sections for a period of time, so long as they keep an eye on the Oxygen. OxyBoost canisters bought from the store can be used to prolong the Oxygen meter to stay underwater for longer. |
| Images:  | Flooded Weather. Here on Vow, the water gradually rises up over the day. <br> <img src="WeatherScreenshots/FloodedWeather.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left">Stormy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy <br> <img src="StormyIcon.png" width="32" align="middle"> <br> |
| Mod:  | Vanilla |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.6 |
| Scrap Value:  | 1.4x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Asteroid-13, Embrion, Secret Labs, Kast, Atlas Abyss, Gloom |
| World Effects:  | Lightning periodically strikes conductive scraps and equipment outside, killing players or enemies caught in the way. Lightning can also strike random locations outside, dealing reduced damage. Lightning striking the ship will toggle the lights and monitor screen off. Lightning becomes more frequent on latergame moons. |
| Enemy Spawn Effects:  | N/A |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Players must listen and watch carefully for items that begin sparking in the inventory or on the ground. When this happens, they should be dropped and backed away from until the lightning strikes. The lightning can sometimes immediately charge and strike the same thing again, so pay close attention. Avoid dumping metal items in dumb spots like directly in front of entrances or the ship to avoid unexpected deaths. When using a cruiser, be careful as lightning will strike the roof where the item was a split second ago. Since the lightning literally comes down to try to hit its target, it can be blocked via ceiling, or sometimes if the player hugs a tree or other tall object, causing it to hit the top of that instead. Lightning randomly strikes around the map, dealing half the damage it does normally. Not much can be done about this. Lightning can also be used to kill enemies. Bait them over conductive things about to be struck to kill them. This is especially useful against Sapsuckers, as they move very predictably and once killed, all their eggs are free to steal. Lightning also seems to target Crates/Safes, making them harder to loot as you must do it quickly before they get struck and destroyed. Stormy is less impactful on smaller moons due to less distance needed to travel with conductive items, and is more impactful on latergame moons where the lightning strikes more frequently. |
| Images:  | Stormy Weather. Random lightning can be seen in the background. <br> <img src="WeatherScreenshots/StormyWeather.jpg" width="720"> <br> A Safe destroyed by lightning not long after the ship landed. <br> <img src="WeatherScreenshots/StormyWeather1.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="HurricaneIcon.png" width="24" align="left">Hurricane</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Hurricane <br> <img src="HurricaneIcon.png" width="32" align="middle"> <br> |
| Mod:  | Wesleys Weathers |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.6 |
| Scrap Value:  | 1.15x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Asteroid-13, Arcadia, Altas Abyss, Gloom, Secret Labs, Kast |
| World Effects:  | Visibility is reduced outside and there is a lot of noise. Debris in the form of trees periodically fall from the sky, landing at player's locations on a delay. |
| Enemy Spawn Effects:  | Bees, Boom Birds, Manticoils, Roaming Locusts, Cutieflys, Nemos and Baboon Hawks will not spawn |
| Scrap Spawn Effects:  | Some scraps spawn outside. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Due to the tracking of the flying trees, players need to constantly move when outside, and either stay close or go separate paths, as following each other on a delay can be dangerous, since a tree aiming for a player ahead may then hit a player following behind. The extra scraps that can be found outside are a nice bonus, but may be difficult to locate due to the lack of visibility. Trees also seem to be able to strike the ship, so be careful. Hurricane is less impactful on smaller moons, as less distance must be traveled in the dangerous conditions and it is easier to locate the bonus scraps outside. |
| Images:  | Hurricane Weather. There is branches blowing around in the air, and it is much more foggy. <br> <img src="WeatherScreenshots/HurricaneWeather.jpg" width="720"> <br> A random piece of scrap spawned outside by the Hurricane. <br> <img src="WeatherScreenshots/HurricaneWeather1.jpg" width="720"> <br> A tree flying towards the player from the sky <br> <img src="WeatherScreenshots/HurricaneWeather2.jpg" width="720"> <br> A flying tree after impact with the ground <br> <img src="WeatherScreenshots/HurricaneWeather3.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="TornadoIcon.png" width="24" align="left">Tornado</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Tornado <br> <img src="TornadoIcon.png" width="32" align="middle"> <br> |
| Mod:  | CodeRebirth |
| Danger Level:  | High |
| Danger Level Modifier: | 1.5 |
| Scrap Value:  | 1.4x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Asteroid-13, Secret Labs, or Halation. |
| World Effects:  | A tornado spawns outside at the start of the day after a small delay, dragging in players over a considerable distance. Once inside of it, players are spun around and smacked into terrain, and eventually thrown out at a random angle. Enemies are unaffected. The tornado moves around the map randomly. |
| Enemy Spawn Effects:  | Bees, Boom Birds, Manticoils, Roaming Locusts, Cutieflys, Nemos and Baboon Hawks will not spawn. -3 Outdoor and Daytime power, +6 indoor power. |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Players should keep as much distance from the Tornado as possible, and avoid using exits that are near it and wait for it to move. Players caught can be teleported out to be saved. Players being dragged in should drop all items immediately to A) reduce their weight to give them a better chance of escaping and B) ensure the items are safe, as if the player is thrown out of bounds with them then they cannot be retrieved. Tornado also increases the amount of inside spawns and lowers the daytime and outside spawns, naturally making any moon more challenging even if the Tornado can be avoided as well as decreasing the chance for beehives, but with the slight benefit of there being less outside enemies later to deal with. Since Tornados are technically an enemy, they will chase after Flaregun rounds, which can be used to manipulate the location of the Tornado. |
| Images:  | Tornado Weather <br> <img src="WeatherScreenshots/TornadoWeather.jpg" width="720"> <br> |

</details>

<details>
<summary>(Special Weathers)</summary>

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left"><img src="FloodedIcon.png" width="24" align="left">Eclipsed + Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Flooded <br> <img src="EclipsedIcon.png" width="32" align="middle"> <img src="FloodedIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | Very High |
| Danger Level Modifier: | 1.3 |
| Scrap Value:  | x1.65  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Asteroid-13, Gratar, Maritopia, Embrion, Arcadia, Atlas Abyss, Rend, Pinnacle, Secret Labs, Kast, Gloom or Sanguine |
| World Effects:  | Water will rise up from a set starting height to a set ending height by the end of the day, varying between moons. On some moons, this will be inverted, and the water will start high and go DOWN to a set height (Inverse Flooded). Water slows down players and eventually drowns them if they are submerged for too long. Players cannot swim. Splashing around in the water generates noise. Enemies are completely unaffected. Every single enemy spawn cycle, 1 extra enemy is spawned (this amount increases on latergame moons). |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside, and Dogs are injected indoors slightly. CountryRoadsCreatures have a 1.5x spawn multiplier. Shrimps, Nemos, Ducks, Bruce, and Blue Lobsters have a 2x spawn multiplier. No Baboon Hawks spawn at nighttime. |
| Scrap Spawn Effects:  | Weapons (Toma Hop, Brrreaker, The Cirnonium Spear, Marrow Splitter, Chainsaw, Bid Red Button, Stop sign, Yield sign, Homemade flashbang, Stun baton, Chammer and Mole Digger) have a 2x spawn rate. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The weathers have a strong synergy, since it takes more time to get between the ship and interior due to the flood, which gives more time for enemies to spawn indoors, and vice versa with the enemies indoors wasting time to allow the flood to get worse. The synergy becomes even stronger late in the day for standard-flooded moons, where the water makes it very hard to avoid the extra enemies, such as Forest Giants who can see through water just fine, and Eyeless Dogs who can hear the splashing through the water. |

</details>

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left"><img src="RainyIcon.png" width="16" align="left">Eclipsed + Rainy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Rainy <br> <img src="EclipsedIcon.png" width="32" align="middle"> <img src="RainyIcon.png" width="24" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | High |
| Danger Level Modifier: | 1.3 |
| Scrap Value:  | 1.425x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Asteroid-13, Arcadia, Atlas Abyss, Secret Labs or Gloom |
| World Effects:  | Adds a random number of quicksand puddles outside, which slow and eventually suffocate players caught in them. Also effects some enemies, though at a much slower pace. Every single enemy spawn cycle, 1 extra enemy is spawned (this amount increases on latergame moons). |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside, and Dogs are injected indoors slightly. CountryRoadsCreatures have a 1.5x spawn multiplier. |
| Scrap Spawn Effects:  | Weapons (Toma Hop, Brrreaker, The Cirnonium Spear, Marrow Splitter, Chainsaw, Bid Red Button, Stop sign, Yield sign, Homemade flashbang, Stun baton, Chammer and Mole Digger) have a 2x spawn rate. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The weathers don't synergise too well, since although the Quicksand does restrict movement slightly which can make avoiding some enemies trickier, the quicksand can also be used to slow and even kill some of the enemies, making it a more neutral addition. |

</details>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left"><img src="FloodedIcon.png" width="24" align="left">Foggy + Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Flooded <br> <img src="FoggyIcon.png" width="32" align="middle"> <img src="FloodedIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | High |
| Danger Level Modifier: | 1 |
| Scrap Value:  | 1.55x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Asteroid-13, Gratar, Maritopia, Embrion, Arcadia, Atlas Abyss, Rend, Pinnacle, Secret Labs, Kast, Gloom or Sanguine |
| World Effects:  | Water will rise up from a set starting height to a set ending height by the end of the day, varying between moons. On some moons, this will be inverted, and the water will start high and go DOWN to a set height (Inverse Flooded). Water slows down players and eventually drowns them if they are submerged for too long. Players cannot swim. Splashing around in the water generates noise. Enemies are completely unaffected. Fog covers the landscape, impairing vision of players and slightly that of enemies. A minor fog appears indoors as well. |
| Enemy Spawn Effects:  | No Bees or nighttime Baboon Hawks spawn, more Blue Lobsters are injected indoors, and the following enemies have a 2x spawn multiplier: Bruce, Mantis Shrimps, Nemos, Ducks, Blue Lobsters. The following enemies get a 1.1x spawn Multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy, Locker |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The 2 weathers have a slight synergy, as when combined they can make navigation much more confusing, and can make getting away from enemies much trickier. The flood water and Fog barely affects enemies, so they strongly benefit from having both effects present at once. |

</details>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left"><img src="RainyIcon.png" width="16" align="left">Foggy + Rainy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Rainy <br> <img src="FoggyIcon.png" width="32" align="middle"> <img src="RainyIcon.png" width="24" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.5 |
| Scrap Value:  | 1.35x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Asteroid-13, Arcadia, Atlas Abyss, Secret Labs or Gloom |
| World Effects:  | Adds a random number of quicksand puddles outside, which slow and eventually suffocate players caught in them. Also effects some enemies, though at a much slower pace. Fog covers the landscape, impairing vision of players and slightly that of enemies. A minor fog appears indoors as well. |
| Enemy Spawn Effects:  | The following enemies get a 1.1x spawn Multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy, Locker |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The two weathers only synergise slightly, as the fog impairing vision makes it harder for players to see Quicksand ahead of time, and makes it harder to utilize the quicksand defensively against enemies. |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left"><img src="FloodedIcon.png" width="24" align="left">Stormy + Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Flooded <br> <img src="StormyIcon.png" width="24" align="middle"> <img src="FloodedIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | Very High |
| Danger Level Modifier: | 1 |
| Scrap Value:  | 1.6x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Asteroid-13, Gratar, Maritopia, Embrion, Arcadia, Atlas Abyss, Rend, Pinnacle, Secret Labs, Kast, Gloom or Sanguine |
| World Effects:  | Lightning periodically strikes conductive scraps and equipment outside, killing players or enemies caught in the way. Lightning can also strike random locations outside, dealing reduced damage. Lightning striking the ship will toggle the lights and monitor screen off. Lightning becomes more frequent on latergame moons. Water will rise up from a set starting height to a set ending height by the end of the day, varying between moons. On some moons, this will be inverted, and the water will start high and go DOWN to a set height (Inverse Flooded). Water slows down players and eventually drowns them if they are submerged for too long. Players cannot swim. Splashing around in the water generates noise. Enemies are completely unaffected. |
| Enemy Spawn Effects:  | No Bees or nighttime Baboon Hawks spawn, more Blue Lobsters are injected indoors, and the following enemies have a 2x spawn multiplier: Bruce, Mantis Shrimps, Nemos, Ducks, Blue Lobsters.  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | These 2 weathers have a strong synergy, as having to drop conductive items during Stormy is very annoying and dangerous when Flooded, as the items will become submerged and be tricky to spot again. This becomes especially dangerous when players don't remember/notify each other of them being there, as the sparking item will be difficult to see and hear with all the Flooded effects going on. It is also much more difficult to bait dogs into conductive items, as any movements in the water will produce noise that alerts the dogs. |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left"> <img src="RainyIcon.png" width="16" align="left">Stormy + Rainy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Rainy <br> <img src="StormyIcon.png" width="24" align="middle"> <img src="RainyIcon.png" width="24" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | High |
| Danger Level Modifier: | 0.9 |
| Scrap Value:  | 1.45x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Asteroid-13, Arcadia, Embrion, Secret Labs, Kast, Atlas Abyss, Gloom |
| World Effects:  | Adds a random number of quicksand puddles outside, which slow and eventually suffocate players caught in them. Also effects some enemies, though at a much slower pace. Lightning periodically strikes conductive scraps and equipment outside, killing players or enemies caught in the way. Lightning can also strike random locations outside, dealing reduced damage. Lightning striking the ship will toggle the lights and monitor screen off. Lightning becomes more frequent on latergame moons. |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The two weathers do not have notable synergy, other than it may be slightly easier to get enemies struck with lightning by using the quicksand to slow them down. |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left"><img src="RainyIcon.png" width="16" align="left"><img src="EclipsedIcon.png" width="24" align="left">Stormy + Rainy + Eclipsed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Rainy + Eclipsed <br> <img src="StormyIcon" width="32" align="middle"> <img src="RainyIcon.png" width="24" align="middle"> <img src="EclipsedIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | Very High |
| Danger Level Modifier: | 1.45 |
| Scrap Value:  | 1.6x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Asteroid-13, Arcadia, Embrion, Secret Labs, Kast, Atlas Abyss, Gloom |
| World Effects:  | Adds a random number of quicksand puddles outside, which slow and eventually suffocate players caught in them. Also effects some enemies, though at a much slower pace. Lightning periodically strikes conductive scraps and equipment outside, killing players or enemies caught in the way. Lightning can also strike random locations outside, dealing reduced damage. Lightning striking the ship will toggle the lights and monitor screen off. Lightning becomes more frequent on latergame moons. Every single enemy spawn cycle, 1 extra enemy is spawned (this amount increases on latergame moons). |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside, and Dogs are injected indoors slightly. CountryRoadsCreatures have a 1.5x spawn multiplier. |
| Scrap Spawn Effects:  | Weapons (Toma Hop, Brrreaker, The Cirnonium Spear, Marrow Splitter, Chainsaw, Bid Red Button, Stop sign, Yield sign, Homemade flashbang, Stun baton, Chammer and Mole Digger) have a 2x spawn rate. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The main effect of having all 3 weathers present, is that the extra enemie spawned via the Eclipse can be killed using the Quicksand + Conductive item combo rather easily which could be very profitable. Besides that, the dangers added by all 3 weathers at once could make the outdoors very oppressive in some situations. |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left"><img src="RainyIcon.png" width="16" align="left"><img src="FloodedIcon.png" width="24" align="left">Stormy + Rainy + Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Rainy + Flooded <br> <img src="StormyIcon.png" width="24" align="middle"> <img src="RainyIcon.png" width="24" align="middle"> <img src="FloodedIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | Extreme |
| Danger Level Modifier: | 1.15 |
| Scrap Value:  | 1.75x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Asteroid-13, Gratar, Maritopia, Embrion, Arcadia, Atlas Abyss, Rend, Pinnacle, Secret Labs, Kast, Gloom or Sanguine |
| World Effects:  | Water will rise up from a set starting height to a set ending height by the end of the day, varying between moons. On some moons, this will be inverted, and the water will start high and go DOWN to a set height (Inverse Flooded). Water slows down players and eventually drowns them if they are submerged for too long. Players cannot swim. Splashing around in the water generates noise. Enemies are completely unaffected. Adds a random number of quicksand puddles outside, which slow and eventually suffocate players caught in them. Also effects some enemies, though at a much slower pace. Lightning periodically strikes conductive scraps and equipment outside, killing players or enemies caught in the way. Lightning can also strike random locations outside, dealing reduced damage. Lightning striking the ship will toggle the lights and monitor screen off. Lightning becomes more frequent on latergame moons. |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Stormy and Flooded have a strong synergy, as having to drop conductive items during Stormy is very annoying and dangerous when Flooded, as the items will become submerged and be tricky to spot again. This becomes especially dangerous when players don't remember/notify each other of them being there, as the sparking item will be difficult to see and hear with all the Flooded effects going on. It is also much more difficult to bait dogs into conductive items, as any movements in the water will produce noise that alerts the dogs. All of this is worsened by the presence of Quicksand from Rainy, further restricting movement and being difficult to spot with the Flood water everywhere. |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left"><img src="RainyIcon.png" width="16" align="left"><img src="FloodedIcon.png" width="24" align="left"><img src="EclipsedIcon.png" width="24" align="left">Stormy + Rainy + Flooded + Eclipsed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Rainy + Flooded + Eclipsed <br> <img src="StormyIcon.png" width="24" align="middle"> <img src="RainyIcon.png" width="24" align="middle"> <img src="FloodedIcon.png" width="32" align="middle"> <img src="EclipsedIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | Extreme |
| Danger Level Modifier: | 1.6 |
| Scrap Value:  | 2.5x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Asteroid-13, Gratar, Maritopia, Embrion, Arcadia, Atlas Abyss, Rend, Pinnacle, Secret Labs, Kast, Gloom or Sanguine |
| World Effects:  | Water will rise up from a set starting height to a set ending height by the end of the day, varying between moons. On some moons, this will be inverted, and the water will start high and go DOWN to a set height (Inverse Flooded). Water slows down players and eventually drowns them if they are submerged for too long. Players cannot swim. Splashing around in the water generates noise. Enemies are completely unaffected. Adds a random number of quicksand puddles outside, which slow and eventually suffocate players caught in them. Also effects some enemies, though at a much slower pace. Lightning periodically strikes conductive scraps and equipment outside, killing players or enemies caught in the way. Lightning can also strike random locations outside, dealing reduced damage. Lightning striking the ship will toggle the lights and monitor screen off. Lightning becomes more frequent on latergame moons. Every single enemy spawn cycle, 1 extra enemy is spawned (this amount increases on latergame moons). |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside, and Dogs are injected indoors slightly. CountryRoadsCreatures have a 1.5x spawn multiplier. No Bees or nighttime Baboon Hawks spawn, more Blue Lobsters are injected indoors, and the following enemies have a 2x spawn multiplier: Bruce, Mantis Shrimps, Nemos, Ducks, Blue Lobsters |
| Scrap Spawn Effects:  | Weapons (Toma Hop, Brrreaker, The Cirnonium Spear, Marrow Splitter, Chainsaw, Bid Red Button, Stop sign, Yield sign, Homemade flashbang, Stun baton, Chammer and Mole Digger) have a 2x spawn rate. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Stormy and Flooded have a strong synergy, as having to drop conductive items during Stormy is very annoying and dangerous when Flooded, as the items will become submerged and be tricky to spot again. This becomes especially dangerous when players don't remember/notify each other of them being there, as the sparking item will be difficult to see and hear with all the Flooded effects going on. It is also much more difficult to bait dogs into conductive items, as any movements in the water will produce noise that alerts the dogs. All of this is worsened by the presence of Quicksand from Rainy, further restricting movement and being difficult to spot with the Flood water everywhere, as well as there just being more enemies outside from Eclipsed. Whilst killing enemies during this weather using a Quicksand + Conductive item combo would be very profitable, it would be tricky to pull off with the Flood water getting in the way. |

</details>

<details>
<summary><img src="RainyIcon.png" width="16" align="left"><img src="BlackoutIcon.png" width="24" align="left">Rainy + Blackout</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Rainy + Blackout <br> <img src="RainyIcon.png" width="24" align="middle"> <img src="BlackoutIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | High |
| Danger Level Modifier: | 1 |
| Scrap Value:  | 1.4x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Desolation, Asteroid-13, Arcadia, Atlas Abyss, Secret Labs or Gloom |
| World Effects:  | Adds a random number of quicksand puddles outside, which slow and eventually suffocate players caught in them. Also effects some enemies, though at a much slower pace. Almost all lights are off outside the ship including inside, and the environment is naturally much darker than normal, to the point of being impossible to navigate without a flashlight (assuming you aren't using cheaty brightness settings). |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside. The following enemies have a 1.5x spawn multiplier: CountryRoadsCreature, Shy guy, Locker, Barber, Coilhead, Rolling Giant, Aloe, Bracken |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Rainy and blackout have a slight synergy, as the darkness outside makes it a bit harder to see thw Quicksand, though this can be mitigated with a flashlight which most players will use when outside, so the synergy is minor. |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left"><img src="SolarFlareIcon.png" width="16" align="left">Stormy + Solar Flare</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Solar Flare <br> <img src="StormyIcon.png" width="24" align="middle"><img src="SolarFlareIcon.png" width="24" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | High |
| Danger Level Modifier: | 0.9 |
| Scrap Value:  | 1.4x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Asteroid-13, Embrion, Secret Labs, Kast, Atlas Abyss, Gloom |
| World Effects:  | Lightning periodically strikes conductive scraps and equipment outside, killing players or enemies caught in the way. Lightning can also strike random locations outside, dealing reduced damage. Lightning striking the ship will toggle the lights and monitor screen off. Lightning becomes more frequent on latergame moons. Electronics malfunction. Batteries drain faster outside, security doors toggle open/shut randomly, turrets randomly go berserk, lights flicker in the facility, the ship monitor screen is distorted, and walkie audio is garbled. Teleporters may also malfunction, and Old Birds may awake or shut off at random. An Aurora effect can be seen in the sky. The severity of the solar flare is random and announced at the start of the day. |
| Enemy Spawn Effects:  | No robot enemies (Besides Old Birds) can spawn (So no Jimothys, Janitors, Nancys, Peacekeepers or Lockers) |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The only slightly synergy between the two weathers is that having to drop conductive items outdoors can prolong how long players are outdoors, which naturally leads to extra battery drain on equipment. |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left">Risk of Rain</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Risk of Rain <br> <img src="StormyIcon.png" width="24" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.9 |
| Scrap Value:  | 1.2x  |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Progressing |
| Moon Filter:  | Cannot appear on Asteroid-13, Arcadia, Embrion, Secret Labs, Kast, Atlas Abyss, Gloom |
| World Effects:  | Halfway through the day, adds a random number of quicksand puddles outside, which slow and eventually suffocate players caught in them. Also effects some enemies, though at a much slower pace. Then near the end of the day, Lightning periodically strikes conductive scraps and equipment outside, killing players or enemies caught in the way. Lightning can also strike random locations outside, dealing reduced damage. Lightning striking the ship will toggle the lights and monitor screen off. Lightning is more frequent on latergame moons. |
| Enemy Spawn Effects:  | No bees can spawn later in the day |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Since during this weather it progresses from Clear, to Rainy to Stormy, players need to be careful about the Quicksand suddenly appearing later, as well as the Storm taking effect later. If possible, transporting as many conductive items back before the Storm takes effect would be a good idea to avoid lightning strikes. Since the storm takes effect late, this time can also be used to kill Eyeless dogs and other enemies outside with lightning. |

</details>

<details>
<summary><img src="HurricaneIcon.png" width="24" align="left">Risk of Rain 2</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Risk of Rain 2 <br> <img src="HurricaneIcon.png" width="32" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.9 |
| Scrap Value:  | 1.2x |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Progressing |
| Moon Filter:  | Cannot appear on Asteroid-13, Arcadia, Altas Abyss, Gloom, Secret Labs, Kast |
| World Effects:  | Halfway through the day, adds a random number of quicksand puddles outside, which slow and eventually suffocate players caught in them. Also effects some enemies, though at a much slower pace. Then near the end of the day, visibility is reduced outside and there is a lot of noise. Debris in the form of trees periodically fall from the sky, landing at player's locations on a delay. |
| Enemy Spawn Effects:  | No bees can spawn later in the day |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Since during this weather it progresses from Clear, to Rainy to Hurricane, players need to be careful about the Quicksand suddenly appearing later, as well as the Hurricane taking effect later. In general, transporting as many heavy/2-handed items back before the Hurricane appears makes transporting all the loot much easier, as the Hurricane will make it more hazardous. |

</details>

<details>
<summary><img src="FloodedIcon.png" width="24" align="left">Flash Flood</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Flash Flood <br> <img src="FloodedIcon.png" width="32" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.85 |
| Scrap Value:  | 1.25x |
| Category:  | Wet |
| Primary weather of Category?  | No |
| Special Weather Type:  | Progressing |
| Moon Filter:  | Cannot appear on Asteroid-13, Gratar, Maritopia, Embrion, Arcadia, Atlas Abyss, Rend, Pinnacle, Secret Labs, Kast, Gloom or Sanguine |
| World Effects:  | Periodically, water appear at a set starting height to a set ending height by the end of the day, varying between moons, and gradually increasing/decreasing each time it happens. On some moons, this will be inverted, and the water will start high and go DECREASE to a set height (Inverse Flooded). Water slows down players and eventually drowns them if they are submerged for too long. Players cannot swim. Splashing around in the water generates noise. Enemies are completely unaffected. |
| Enemy Spawn Effects:  | No Bees or nighttime Baboon Hawks spawn, more Blue Lobsters are injected indoors, and the following enemies have a 2x spawn multiplier: Bruce, Mantis Shrimps, Nemos, Ducks, Blue Lobsters |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Unlike a normal flood, during a Flash Flood the water appears and disappears periodically, and does so instantly. Because of this, items can be brought back much faster whenever the water is gone compared to normal flooded. However, players must be careful to not be caught when the flood suddenly appears again, as they will become immediately submerged, which can be especially lethal if they are already low on Oxygen or are in a particularly deep area. |

</details>

</details>

***

# Hot Weathers

<details>
<summary><img src="DustCloudsIcon.png" width="24" align="left">Dust Clouds</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Dust Clouds <br> <img src="DustCloudsIcon.png" width="32" align="middle"> <br> |
| Mod:  | Vanilla / WeatherInjector |
| Danger Level:  | Low |
| Danger Level Modifier: | 0.15 |
| Scrap Value:  | 0.75x, but scrap has a 2x amount spawn multiplier  |
| Category:  | Hot |
| Primary weather of Category?  | Yes |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Rend, Dine, Titan or Pinnacle. |
| World Effects:  | A minor beige fog over the landscape that fluctuates in intensity, which can be very hard to notice on some moons, similar to the one seen on Experimentation. Enemies are not affected by it. |
| Enemy Spawn Effects:  | Bees and Sapsuckers have a 2x spawn multiplier |
| Scrap Spawn Effects:  | Scraps have lower value than normal, but 2x the amount spawns in |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The weather in it's base, is a less impactful version of Foggy. The fog "rolls" in and out overtime, meaning you can see things further away if you wait slightly. The real effect of Dust Clouds, similar to Cloudy, is it's effect on scrap. The global lowering of scrap value but increase to the number of scraps shifts the priorities when looting. Normal bonus sources of profit, such as Bees, Sapsucker Eggs, enemy bodies, Apparatus, and items from Safes/Crates are less valuable compared to normal, making them less worth interacting with (Especially Sapsucker Eggs and Safes, as these often cost a resource to obtain, so it makes more sense to save those resources for a future moon with a better scrap value multiplier.) Instead, the focus on Dust Clouds is to bring back as many items as possible. For this reason, Dust Clouds pairs nicely with the Cruiser and with larger lobby sizes, as well as maps with small interiors. It also makes the chance of finding special scraps (Like Dice, Weapons etc.) much higher, which can be found from a scan on the ship. Dust Clouds has less impact on smaller moons as you have less distance to carry all the items back. |
| Images:  | Dust Clouds Weather. A beige fog washes over the landscape. <br> <img src="WeatherScreenshots/DustCloudsWeather.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="HeatwaveIcon.png" width="24" align="left">Heatwave</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Heatwave <br> <img src="HeatwaveIcon.png" width="32" align="middle"> <br> |
| Mod:  | LethalElementsTheta |
| Danger Level:  | Low |
| Danger Level Modifier: | 0.2 |
| Scrap Value:  | 1.2x  |
| Category:  | Hot |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | Can only appear on Experimentation, Assurance, Offense, Embrion, Arcadia, Maritopia, Secret Labs, Artifice, Aquatis, Gorgonzola, Halation, Vow, Adamance, March, Sanguine, Atlantica, Desolation, Etern, Gratar, Hydro, Kast, Collateral and Mazon. |
| World Effects:  | Players outside slowly build up a heatstroke effect, which slows movement, increases stamina loss and decreases stamina gain, and distorts vision slightly (most visible by looking at the edge of the screen). Enemies are unaffected. The effect wears off when in shade, or when inside the ship / interior. |
| Enemy Spawn Effects:  | Bees and Ducks have a 2x spawn multiplier. Bruce, Mantis Shrimps, Nemos and Blue Lobsters have a 1.5x spawn multiplier. |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Heatwave makes travelling outside a bit slower and a bit more dangerous, due to the slowing effects and distorted vision. Moving between areas of shade to hold off the effects is key, as well as taking small breaks in the ship and interior to reset the heatstroke effect. Heatwave still takes effect at night when enemies spawn, so trying to get heavier items/2-handed items back to the ship earlier in the day is helpful to avoid issues. Heatwave is less impactful on smaller moons as less distance needs to be covered to bring the items back during the heat effect. |
| Images:  | Heatwave Weather. The screen is distorted slightly with a heatwave effect, making things blurry. <br> <img src="WeatherScreenshots/HeatwaveWeather.jpg" width="720"> <br> |

</details>

<details>
<summary>(Special Weathers)</summary>

<details>
<summary><img src="HeatwaveIcon.png" width="24" align="left"><img src="MajoraMoonIcon.png" width="24" align="left">Heatwave + Majora</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Heatwave + Majora <br> <img src="HeatwaveIcon.png" width="32" align="middle"> <img src="MajoraMoonIcon.png" width="32" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Very High |
| Danger Level Modifier: | 0.8 |
| Scrap Value:  | 1.8x  |
| Category:  | Hot |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Can only appear on Experimentation, Assurance, Offense, Embrion, Arcadia, Maritopia, Secret Labs, Artifice, Aquatis, Gorgonzola, Halation, Vow, Adamance, March, Sanguine, Atlantica, Desolation, Etern, Gratar, Hydro, Kast, Collateral and Mazon. |
| World Effects:  | Players outside slowly build up a heatstroke effect, which slows movement, increases stamina loss and decreases stamina gain, and distorts vision slightly (most visible by looking at the edge of the screen). Enemies are unaffected. The effect wears off when in shade, or when inside the ship / interior. A giant Majora Moon is in the sky, which draws closer, eventually crashing into the moon, ending the trip and killing all players not inside the ship and Causing the ship to leave. The world's fog is also cleared up by the Majora moon as soon as the ship lands, increasing visibility. |
| Enemy Spawn Effects:  | Bees and Ducks have a 2x spawn multiplier. Bruce, Mantis Shrimps, Nemos and Blue Lobsters have a 1.5x spawn multiplier. |
| Scrap Spawn Effects:  | A Majora Mask scrap is guaranteed to spawn indoors somewhere. Moon Tears periodically fall from the sky outside.  |
| Interior Spawn Effects:  | The Raven Manor, SCP and ACF interiors are injected with fair weights. |
| Strategy:  | These weathers have a simple but dangerous synergy, as the Heatwave slows down players outside, which makes getting the items back in a hurry more difficult with the impending Moon crashing. It also makes collecting Moon Tears slower. |

</details>

</details>

***

# Cold Weathers

<details>
<summary><img src="SnowfallIcon.png" width="24" align="left">Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Snowfall <br> <img src="SnowfallIcon.png" width="32" align="middle"> <br> |
| Mod:  | LethalElementsTheta |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.3 |
| Scrap Value:  | 1.3x  |
| Category:  | Cold |
| Primary weather of Category?  | Yes |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Experimentation, Assurance, Offense, Embrion, Asteroid-13, Arcadia, Halation, Maritopia, Gloom, Atlas Abyss, Secret Labs, Atlantica, Gratar and Etern. |
| World Effects:  | Snow falls onto the landscape, gradually building up. Snow slows players and reduces visibility but does not effect enemies at all. Water is also frozen on most moons, meaning players can walk over it. Snow can be cleared somewhat by repeatedly walking through, using a shovel or using a cruiser. |
| Enemy Spawn Effects:  | Bees, Ogopogos, Tulip Snakes, Roaming Locusts, Cutieflys, Cactus Giants and Baboon Hawks won't spawn. |
| Scrap Spawn Effects:  | Gifts have a 2x spawn multiplier. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Functionally the weather is effectively less severe flooded. The same principles apply: You want to loot quickly before it builds up, and its more impactful on larger moons. Unlike flooded however, entire entrances don't begin submerged on some moons, and the frozen water can sometimes be useful for avoiding otherwise fatal slips. Shovelling or Cruising a route from ship to entrance(s) can make traversal much easier outside. A mental note should be made of any hazards or loot on the floor before the snow covers them up, and in general Beartraps are hard to avoid in this weather. The weather becomes much more deadly late in the day, when enemies begin to roam around and aren't affected by the snow. Snowfall is less impactful on smaller moons as you don't need to travel as far in the snow. |
| Images:  | Snowfall Weather. Snow has begun building up around the landscape. <br> <img src="WeatherScreenshots/SnowfallWeather.jpg" width="720"> <br> The River on Vow leading up to the Dam has been frozen over. <br> <img src="WeatherScreenshots/SnowfallWeather1.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="BlizzardIcon.png" width="24" align="left">Blizzard</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blizzard <br> <img src="BlizzardIcon.png" width="32" align="middle"> <br> |
| Mod:  | LethalElementsTheta |
| Danger Level:  | High |
| Danger Level Modifier: | 0.6 |
| Scrap Value:  | 1.45x  |
| Category:  | Cold |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Experimentation, Assurance, Offense, Embrion, Asteroid-13, Arcadia, Halation, Maritopia, Gloom, Atlas Abyss, Secret Labs, Atlantica, Gratar and Etern. |
| World Effects:  | Similar to Snowfall, except the snow already starts built up, players are pushed around outside, visibility is reduced, and players can periodically take damage outside if caught during a strong gust. Also, prolonged exposure outdoors to the snow builds up a frostbite effect, which damages players periodically. |
| Enemy Spawn Effects:  | Bees, Ogopogos, Tulip Snakes, Roaming Locusts, Cutieflys, Cactus Giants and Baboon Hawks won't spawn. |
| Scrap Spawn Effects:  | Gifts have a 2x spawn multiplier. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The same strategy applies as in Snowfall, except players should now also minimise how much they are outside to avoid the random damage applied by the weather. The pushing effect should also be carefully observed when near cliffs or parkour to avoid deaths. Staying indoors or in the ship for a while will help remove the debuff, and making sure to only take short trips outdoors minimises the chances of taking damage from the Blizzard. |
| Images:  | Blizzard Weather. Compared to Snowfall, the fog is thicker, and the snow is building up faster. <br> <img src="WeatherScreenshots/BlizzardWeather.jpg" width="720"> <br> |

</details>

<details>
<summary>(Special Weathers)</summary>

<details>
<summary><img src="BlackoutIcon.png" width="24" align="left"> <img src="SnowfallIcon.png" width="24" align="left"> Blackout + Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout + Snowfall <br> <img src="BlackoutIcon.png" width="32" align="middle"> <img src="SnowfallIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | High |
| Danger Level Modifier: | 1 |
| Scrap Value:  | 1.5x  |
| Category:  | Cold |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Desolation, Experimentation, Assurance, Offense, Embrion, Asteroid-13, Arcadia, Halation, Maritopia, Gloom, Atlas Abyss, Secret Labs, Atlantica, Gratar |
| World Effects:  | Snow falls onto the landscape, gradually building up. Snow slows players and reduces visibility but does not effect enemies at all. Water is also frozen on most moons, meaning players can walk over it. Snow can be cleared somewhat by repeatedly walking through, using a shovel or using a cruiser. Almost all lights are off outside the ship including inside, and the environment is naturally much darker than normal, to the point of being impossible to navigate without a flashlight (assuming you aren't using cheaty brightness settings). |
| Enemy Spawn Effects:  | Bees, Ogopogos, Tulip Snakes, Roaming Locusts, Cutieflys, Cactus Giants and Baboon Hawks won't spawn. CountryRoadsCreatures are injected outside. The following enemies have a 1.5x spawn multiplier: CountryRoadsCreature, Shy guy, Locker, Barber, Coilhead, Rolling Giant, Aloe, Bracken |
| Scrap Spawn Effects:  | Gifts have a 2x spawn multiplier. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The Blackout and Snowfall synergise slightly, as Snowfall adds a slight fog which makes flashlights harder to use, yet the blackout demands use of a flashlight. In general, visibility and navigation outside is more difficult with both weathers being active. |

</details>

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left"> <img src="SnowfallIcon.png" width="24" align="left">Eclipsed + Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Snowfall <br> <img src="EclipsedIcon.png" width="32" align="middle"> <img src="SnowfallIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | High |
| Danger Level Modifier: | 1.3 |
| Scrap Value:  | 1.55x  |
| Category:  | Cold |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Experimentation, Assurance, Offense, Embrion, Asteroid-13, Arcadia, Halation, Maritopia, Gloom, Atlas Abyss, Secret Labs, Atlantica, Gratar |
| World Effects:  | Snow falls onto the landscape, gradually building up. Snow slows players and reduces visibility but does not effect enemies at all. Water is also frozen on most moons, meaning players can walk over it. Snow can be cleared somewhat by repeatedly walking through, using a shovel or using a cruiser. Every single enemy spawn cycle, 1 extra enemy is spawned (this amount increases on latergame moons). |
| Enemy Spawn Effects:  | Bees, Ogopogos, Tulip Snakes, Roaming Locusts, Cutieflys, Cactus Giants and Baboon Hawks won't spawn. CountryRoadsCreatures are injected outside, and Dogs are injected indoors slightly. CountryRoadsCreatures have a 1.5x spawn multiplier. |
| Scrap Spawn Effects:  | Gifts have a 2x spawn multiplier. Weapons (Toma Hop, Brrreaker, The Cirnonium Spear, Marrow Splitter, Chainsaw, Bid Red Button, Stop sign, Yield sign, Homemade flashbang, Stun baton, Chammer and Mole Digger) have a 2x spawn rate. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The snow present makes the Eclipse more dangerous, as the enemies that spawn outside aren't affected by the snow, making escaping them more tricky. |

</details>

<details>
<summary><img src="SnowfallIcon.png" width="24" align="left"><img src="SolarFlareIcon.png" width="16" align="left">Aurora Borealis</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Aurora Borealis <br> <img src="SnowfallIcon.png" width="32" align="middle"> <img src="SolarFlareIcon.png" width="24" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | High |
| Danger Level Modifier: | 0.9 |
| Scrap Value:  | 1.5x  |
| Category:  | Cold |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Experimentation, Assurance, Offense, Embrion, Asteroid-13, Arcadia, Halation, Maritopia, Gloom, Atlas Abyss, Secret Labs, Atlantica, Gratar |
| World Effects:  | Snow falls onto the landscape, gradually building up. Snow slows players and reduces visibility but does not effect enemies at all. Water is also frozen on most moons, meaning players can walk over it. Snow can be cleared somewhat by repeatedly walking through, using a shovel or using a cruiser. Electronics malfunction. Batteries drain faster outside, security doors toggle open/shut randomly, turrets randomly go berserk, lights flicker in the facility, the ship monitor screen is distorted, and walkie audio is garbled. Teleporters may also malfunction, and Old Birds may awake or shut off at random. An Aurora effect can be seen in the sky. The severity of the solar flare is random and announced at the start of the day. |
| Enemy Spawn Effects:  | Bees, Ogopogos, Tulip Snakes, Roaming Locusts, Cutieflys, Cactus Giants and Baboon Hawks won't spawn. No robot enemies (Besides Old Birds) can spawn (So no Jimothys, Janitors, Nancys, Peacekeepers or Lockers). |
| Scrap Spawn Effects:  | Gifts have a 2x spawn multiplier. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Being a combination of Snowfall and Solar Flare, these weathers only have a slight synergy, where the snow makes traversing outside slower which pairs badly with the Solar Flare reducing battery life an extra amount when outdoors. Players can combat this by trying to stick to the same path repeatedly when travelling to the interior, so that the snow gets cleared and there is a fast path to get in to avoid the Solar Flare's effect. |

</details>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left"><img src="SnowfallIcon.png" width="24" align="left">Foggy + Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Snowfall <br> <img src="FoggyIcon.png" width="32" align="middle"><img src="SnowfallIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | High |
| Danger Level Modifier: | 0.6 |
| Scrap Value:  | 1.45x  |
| Category:  | Cold |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Experimentation, Assurance, Offense, Embrion, Asteroid-13, Arcadia, Halation, Maritopia, Gloom, Atlas Abyss, Secret Labs, Atlantica, Gratar |
| World Effects:  | Snow falls onto the landscape, gradually building up. Snow slows players and reduces visibility but does not effect enemies at all. Water is also frozen on most moons, meaning players can walk over it. Snow can be cleared somewhat by repeatedly walking through, using a shovel or using a cruiser. Fog covers the landscape, impairing vision of players and slightly that of enemies. A minor fog appears indoors as well. |
| Enemy Spawn Effects:  | Bees, Ogopogos, Tulip Snakes, Roaming Locusts, Cutieflys, Cactus Giants and Baboon Hawks won't spawn. The following enemies get a 1.1x spawn Multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy, Locker |
| Scrap Spawn Effects:  | Gifts have a 2x spawn multiplier. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | These weathers slightly mirror how Blizzard works, since it is Snowfall with reduced visisbilty. Whilst the other effect of Blizzard aren't present, Foggy generally reduces the visibility much more than Snowfall and Blizzard do usually, making navigating much harder. It would be very easy to get lost with such reduced visibility and everything eventually getting coated in snow, so clearing a path through the snow to the nearest entrance and being careful to not stray too far from it is best advised. |

</details>

<details>
<summary><img src="BlizzardIcon.png" width="24" align="left"><img src="SnowfallIcon.png" width="24" align="left">Blizzard > Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blizzard > Snowfall <br> <img src="BlizzardIcon.png" width="32" align="middle"> <img src="SnowfallIcon.png" width="32" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.9 |
| Scrap Value:  | 1.35x  |
| Category:  | Cold |
| Primary weather of Category?  | No |
| Special Weather Type:  | Progressing |
| Moon Filter:  | Cannot appear on Experimentation, Assurance, Offense, Embrion, Asteroid-13, Arcadia, Halation, Maritopia, Gloom, Atlas Abyss, Secret Labs, Atlantica, Gratar |
| World Effects:  | Similar to Snowfall, except the snow already starts built up, players are pushed around outside, visibility is reduced, and players can periodically take damage outside if caught during a strong gust. Also, prolonged exposure outdoors to the snow builds up a frostbite effect, which damages players periodically. Snow falls onto the landscape, gradually building up. Snow slows players and reduces visibility but does not effect enemies at all. Water is also frozen on most moons, meaning players can walk over it. Snow can be cleared somewhat by repeatedly walking through, using a shovel or using a cruiser. |
| Enemy Spawn Effects:  | Bees, Ogopogos, Tulip Snakes, Roaming Locusts, Cutieflys, Cactus Giants and Baboon Hawks won't spawn. |
| Scrap Spawn Effects:  | Gifts have a 2x spawn multiplier. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Compared to a normal Blizzard, this weather is easier to handle, since the Blizzard effect wears off and you are just left with a normal Snowfall. This makes getting into the interior a bit harder earlier in the day, but easier later in the day. Whilst this makes bringing items back later in the day slightly easier, this would be paired with outside enemies beginning to spawn, and it also makes collecting Safes/Crates trickier, as you have to choose between collecting it early when the weather is more dangerous, or collecting them late when the blizzard subsides but more outside enemies spawn. |

</details>

<details>
<summary><img src="SnowfallIcon.png" width="24" align="left"><img src="BlizzardIcon.png" width="24" align="left">Snowfall > Blizzard</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Snowfall > Blizzard <br> <img src="SnowfallIcon" width="32" align="middle"> <img src="BlizzardIcon.png" width="32" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.9 |
| Scrap Value:  | 1.35x  |
| Category:  | Cold |
| Primary weather of Category?  | No |
| Special Weather Type:  | Progressing |
| Moon Filter:  | Cannot appear on Experimentation, Assurance, Offense, Embrion, Asteroid-13, Arcadia, Halation, Maritopia, Gloom, Atlas Abyss, Secret Labs, Atlantica, Gratar |
| World Effects:  | Similar to Snowfall, except the snow already starts built up, players are pushed around outside, visibility is reduced, and players can periodically take damage outside if caught during a strong gust. Also, prolonged exposure outdoors to the snow builds up a frostbite effect, which damages players periodically. Snow falls onto the landscape, gradually building up. Snow slows players and reduces visibility but does not effect enemies at all. Water is also frozen on most moons, meaning players can walk over it. Snow can be cleared somewhat by repeatedly walking through, using a shovel or using a cruiser. |
| Enemy Spawn Effects:  | Bees, Ogopogos, Tulip Snakes, Roaming Locusts, Cutieflys, Cactus Giants and Baboon Hawks won't spawn. |
| Scrap Spawn Effects:  | Gifts have a 2x spawn multiplier. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Blizzard is a harder variant of Snowfall, so the weather changing from Snowfall to Blizzard makes it much harder to bring loot back later in the day. Heavy-2-handed items should be prioritized earlier in the day to avoid this issue. |

</details>

</details>

***

# Random Event Weathers

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left">Eclipsed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed <br> <img src="EclipsedIcon.png" width="32" align="middle"> <br> |
| Mod:  | Vanilla |
| Danger Level:  | High |
| Danger Level Modifier: | 1 |
| Scrap Value:  | 1.4x  |
| Category:  | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | Every single enemy spawn cycle, 1 extra enemy is spawned (this amount increases on latergame moons) |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside, and Dogs are injected indoors slightly. CountryRoadsCreatures have a 1.5x spawn multiplier. |
| Scrap Spawn Effects:  | Weapons (Toma Hop, Brrreaker, The Cirnonium Spear, Marrow Splitter, Chainsaw, Bid Red Button, Stop sign, Yield sign, Homemade flashbang, Stun baton, Chammer and Mole Digger) have a 2x spawn rate. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Players should treat being outside at the start of the day like how they would when outside at night on normal weather (lookout for enemies, be careful making noise etc.). Players should also expect to find enemies immediately upon entering. Other than that, the strategy doesn't change much, but it does make trips much harder. Collecting Beehives and other outside loot (or even items from the dropship) is much riskier than usual, though hunting enemies may be more profitable due to the increased body values, as well as weapons spawning in more frequently. Eclipsed is less impactful on moons lacking dangerous outside enemies / enemies players are comfortable handling, as thats the main effect from the weather mitigated. |
| Images:  | Eclipsed Weather. The skybox and landscape is much more red and darker than usual. <br> <img src="WeatherScreenshots/EclipsedWeather.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="EarthquakesIcon.png" width="24" align="left">Earthquakes</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Earthquakes <br> <img src="EarthquakesIcon.png" width="32" align="middle"> <br> |
| Mod:  | Wesleys Weathers |
| Danger Level:  | Low |
| Danger Level Modifier: | 0.1 |
| Scrap Value:  | 1.1x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type: | N/A |
| Moon Filter:  | N/A |
| World Effects:  | Periodically rocks fall down at set spots indoors, dealing heavy damage to players caught underneath. It is signalled by a screen shake, rumbling sound and dust particles. |
| Enemy Spawn Effects: | Worms are injected indoors, and have a 3x spawn multiplier |
| Scrap Spawn Effects: | N/A |
| Interior Spawn Effects: | N/A |
| Strategy:  | Whilst they sound scary, Earthquakes end up being a very minor effect. The rocks will always fall at the same spots in an interior during that day, meaning once you see it happen once, you can make a mental note of where the rocks fall to avoid it next time. This makes the first encounter random and has a chance for some people to randomly die or take heavy damage, but most of the time this will not happen. In our pack, Earthquakes also cause Worms to spawn indoors, which synergise dangerous with the interior as they also cause a rumbling effect, which may confuse and disorient players. |
| Images:  | Earthquakes Weather. Dust appears on the ground outside periodically when an Earthquake occurs indoors. <br> <img src="WeatherScreenshots/EarthquakesWeather.jpg" width="720"> <br> Some rocks collapse down indoors. <br> <img src="WeatherScreenshots/EarthquakesWeather1.jpg" width="720"> <br> The boulders leftover now block the way temporarily. <br> <img src="WeatherScreenshots/EarthquakesWeather2.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="SolarFlareIcon.png" width="16" align="left">Solar Flare</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Solar Flare <br> <img src="SolarFlareIcon.png" width="24" align="middle"> <br> |
| Mod:  | LethalElementsTheta |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.6 |
| Scrap Value:  | 1.25x |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | Electronics malfunction. Batteries drain faster outside, security doors toggle open/shut randomly, turrets randomly go berserk, lights flicker in the facility, the ship monitor screen is distorted, and walkie audio is garbled. Teleporters may also malfunction, and Old Birds may awake or shut off at random. An Aurora effect can be seen in the sky. The severity of the solar flare is random and announced at the start of the day. |
| Enemy Spawn Effects:  | No robot enemies (Besides Old Birds) can spawn (So no Jimothys, Janitors, Nancys, Peacekeepers or Lockers). |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The weather effectively means no speaking through walkies or seeing people on the monitor screen. Walkies however can still be typed through. Battery items should avoid being turned on outside to conserve power. Rarely, security doors may shut with unfortunate timing and trap/kill players, so a Hacking Tool might be worth bringing in. Similarly, care should be taken when behind turrets, as if the turret randomly goes beserk it can be a dangrous position to stand in compared to normal where it is safe usually. Other than that, Solar Flare has little to no effect on players not using any gear at all. Solar Flare is less impactful on smaller moons due to less distance needed to travel outside with the effect active. |
| Images:  | Solar Flare Weather. The sun has flares coming off of it. <br> <img src="WeatherScreenshots/SolarFlareWeather.jpg" width="720"> <br> A better view of the Sun. <br> <img src="WeatherScreenshots/SolarFlareWeather1.jpg" width="720"> <br> An Aurora Borealis effect, visible at night. <br> <img src="WeatherScreenshots/SolarFlareWeather2.jpg" width="720"> <br> Monitor distortion caused by the Weather. The effect varies depending on the strength of the Solar Flare. <br> <img src="WeatherScreenshots/SolarFlareWeather3.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="BlackoutIcon.png" width="24" align="left">Blackout</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout <br> <img src="BlackoutIcon.png" width="32" align="middle"> <br> |
| Mod:  | MrovWeathers |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.7 |
| Scrap Value:  | 1.35x  |
| Category: | Random Event |
| Primary weather of Category? | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Asteroid-13 and Desolation  |
| World Effects:  | Almost all lights are off outside the ship including inside, and the environment is naturally much darker than normal, to the point of being impossible to navigate without a flashlight (assuming you aren't using cheaty brightness settings). |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside. The following enemies have a 1.5x spawn multiplier: CountryRoadsCreature, Shy guy, Locker, Barber, Coilhead, Rolling Giant, Aloe, Bracken |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Like Foggy, knowledge of the outside layout of the moon is extremely important to minimise getting lost, but even then a flashlight is strongly recommended. The reliance on them makes this weather almost a 100% avoidance unless you have flashlights. Since its dark inside too, battery should be conserved as much as possible, as running out can often always cause a player to get lost. Radar boosters are a endless source of light around you, making them surprisingly useful. |
| Images:  | Blackout Weather. There is no light outside aside from the ship's rotating spotlights. <br> <img src="WeatherScreenshots/BlackoutWeather.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="ToxicSmogIcon.png" width="24" align="left">Toxic Smog</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Toxic Smog <br> <img src="ToxicSmogIcon.png" width="32" align="middle"> <br> |
| Mod:  | LethalElementsTheta |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.7 |
| Scrap Value:  | 1.35x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | Very similar to Foggy, except it is green and there is pockets of a thicker, darker gas that damages players overtime and visually gives them the TZP effect. These gas pockets spawn indoors as well as outdoors. Enemies are unaffected. |
| Enemy Spawn Effects:  | Bees, Boom Birds, Manticoils, Roaming Locusts, Cutieflys, Nemos and Baboon Hawks won't spawn. |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The outside strategy remains the same as Foggy, except you should now avoid the gas pockets too. Inside however is worse, as the gas pockets make staying near them dangerous, which can cause problems on small claustrophobic interiors, when dealing with enemies, or when avoiding other traps. On larger interiors and moons, the weather is less impactful due to the gas being spread out, yet the fog is easier to deal with on smaller moons due to less distance needing to be covered. The lack of Bees and other entities outside both makes the daytime safer as well as makes it less profitable to explore, so players should focus on just getting inside. |
| Images:  | Toxic Smog Weather. The fog is thick and hard to see through, and darker pockets of damaging gas can be seen. <br> <img src="WeatherScreenshots/ToxicSmogWeather.jpg" width="720"> <br> A closer view of one of the damaging pockets of Gas. <br> <img src="WeatherScreenshots/ToxicSmogWeather1.jpg" width="720"> <br> One of the gas pockets that has spawned indoors. <br> <img src="WeatherScreenshots/ToxicSmogWeather2.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="MeteorShowerIcon.png" width="24" align="left">Meteor Shower</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Meteor Shower <br> <img src="MeteorShowerIcon.png" width="32" align="middle"> <br> |
| Mod:  | CodeRebith |
| Danger Level:  | Very High |
| Danger Level Modifier: | 1.5 |
| Scrap Value:  | 1.5x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | Meteors rain down over the course of the day, insta-killing players hit by them directly as well as doing AoE damage, and leaving behind fire which damages players overtime in it. The explosions affect enemies, but not the fire. Meteors can strike entrances or directly into the ship. After around 5:30pm, the meteors stop raining down. |
| Enemy Spawn Effects:  | Bees, Boom Birds, Manticoils, Roaming Locusts, Cutieflys, Nemos, Redwood Giants and Baboon Hawks won't spawn. -3 Outdoor and Daytime power, +6 indoor power. |
| Scrap Spawn Effects:  | Gems will spawn outside from destroyed meteors. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Meteor showers encourage players to dash towards entrances or inverse in as soon as possible to minimize the chance of being struck. Since meteors stop after 6pm, the general strategy is to wait inside until the meteors stop, and then come outside late to bring items back safely and collect gems. As its unsafe to stay in the ship during a meteor shower, this makes having a ship guy or recharging equipment more challenging. This also means players stay indoors more, where the power level is also increased, increasing the chance of encounters with dangerous enemies. Outside, Meteors can be dodged if you look directly up at them and watch their trajectory to predict where they will land. Searching for Beehives or other outside loot is strongly advised against until later in the day, and even then the chance for bees is decreased due to the power level changes. The Meteors also destroy Crates/Safes, as well as trees, rendering the landscape outside bare. Meteor Showers are more impactful on smaller moons due to a smaller area where the same amount of meteors will strike, compared to large moons where they spread out. However this also means its easier to gems spawned from the Meteors. |
| Images:  | Meteor Shower Weather. The skybox is red and darker, but the meteors haven't started falling yet. <br> <img src="WeatherScreenshots/MeteorShowerWeather.jpg" width="720"> <br> Meteors have begun raining down. A Safe has been burned and destroyed by it. <br> <img src="WeatherScreenshots/MeteorShowerWeather1.jpg" width="720"> <br> A gem that has spawned from one of the crashed meteors. <br> <img src="WeatherScreenshots/MeteorShowerWeather2.jpg" width="720"> <br> By the end of the day when the meteors have stopped, the landscape has been ruined by the meteors, with all the trees being destroyed, leaving no cover from enemies like Forest Giants. <br> <img src="WeatherScreenshots/MeteorShowerWeather3.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="BloodyNightIcon.png" width="24" align="left">Bloody Night</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Bloody Night <br> <img src="BloodyNightIcon.png" width="32" align="middle"> <br> |
| Mod:  | Legend Weathers / ZetasPackCustomisations |
| Danger Level:  | High |
| Danger Level Modifier: | 0.6 |
| Scrap Value:  | 1.3x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | Progressing |
| Moon Filter:  | N/A |
| World Effects:  | Towards the end of the day, the sky turns red with a giant Blood Moon in the sky, and enemies gain the ability to respawn after death after a small cooldown. |
| Enemy Spawn Effects:  | Dogs are injected indoors, Masked are injected into outside daytime spawns, and CountryRoadsCreatures are injected outdoors at night. |
| Scrap Spawn Effects:  | Weapons (Toma Hop, Brrreaker, The Cirnonium Spear, Marrow Splitter, Chainsaw, Bid Red Button, Stop sign, Yield sign, Homemade flashbang, Stun baton, Chammer and Mole Digger) have a 2x spawn rate. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Similar to Meteor Shower, Bloody Night is a dangerous but very profitable weather if taken advantage of properly. Since it requires staying until the end of the day to utilize fully, it's important to loot as much as possible prior to that point. Once the respawn effect begins, enemies can be farmed continously for scraps. This is most effective with a shotguns against enemies like Nutcrackers indoors, where they can easily be 1-shot back to back. Using the ship door to kill Eyeless dogs is also an easy to repeat farmable method for killing them. For players really looking to maximise profits, it might be worth sparing enemies earlier in the day so the respawn mechanic can be taken advantage of later in the day, or else the killed enemy will not be able to respawn. |
| Images:  | Bloody Night Weather. This effect is only seen late in the day when the event triggers. <br> <img src="WeatherScreenshots/BloodyNightWeather.jpg" width="720"> <br> An enemy killed during the event. <br> <img src="WeatherScreenshots/BloodyNightWeather1.jpg" width="720"> <br> After sometime, particles have appeared where it died. <br> <img src="WeatherScreenshots/BloodyNightWeather2.jpg" width="720"> <br> The enemy has now reincarnated. <br> <img src="WeatherScreenshots/BloodyNightWeather3.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="ForsakenIcon.png" width="24" align="left">Forsaken</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Forsaken <br> <img src="ForsakenIcon.png" width="32" align="middle"> <br> |
| Mod:  | Wesleys Weathers |
| Danger Level:  | High |
| Danger Level Modifier: | 1 |
| Scrap Value:  | 1.45x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | New spooky enemies are forced into the spawns for the moon. A minor red fog, rain effect and unique music is present outside, along with puddles of blood (purely visual). |
| Enemy Spawn Effects:  | Dogs are injected indoors, and CountryRoadsCreatures are injected outdoors at night. The following enemies receive a 1.1x spawn multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy and Locker. New enemy reskins are injected inside: Floating Head (Bracken) and Emma (Ghost Girl)|
| Scrap Spawn Effects:  | Shy Guy Paintings have a 1.5x spawn multiplier, and Slenderman Pages have a 6x spawn multiplier  |
| Interior Spawn Effects:  | N/A |
| Strategy:  | There is very little extra strategy to the weather. More deadly entities have been added to the spawn pools, and in general the spooky/deadly enemies have higher spawn rates, though this is paired with the higher scrap value. However, unlike Eclipse, the extra spawns do not scale higher on latergame moons, making Forsaken deadlier compared to Eclipsed on early game moons, but less deadly on latergame moons. |
| Images:  | Forsaken Weather. The sky is dark and red, and there is a blood rain effect present. <br> <img src="WeatherScreenshots/ForsakenWeather.jpg" width="720"> <br> A patch of purely-visual blood outside. <br> <img src="WeatherScreenshots/ForsakenWeather1.jpg" width="720"> <br> A Floating Head enemy spotted at the end of a dark corridor, exclusive to this weather (Bracken Reskin). <br> <img src="WeatherScreenshots/ForsakenWeather2.jpg" width="720"> <br> The Floating Head attacking after being stared at for too long. <br> <img src="WeatherScreenshots/ForsakenWeather3.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="HallowedIcon.png" width="24" align="left">Hallowed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Hallowed <br> <img src="HallowedIcon.png" width="32" align="middle"> <br> |
| Mod:  | Wesleys Weathers |
| Danger Level:  | High |
| Danger Level Modifier: | 1 |
| Scrap Value:  | 1.45x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Asteroid-13 |
| World Effects:  | Skull-traps spawn outside in random spots. A minor fog and dark lighting are adding outside, along with some floating candles. |
| Enemy Spawn Effects:  | Dogs, Arachnoheads, Creakers and Corpsecrawlers are injected indoors, and CountryRoadsCreatures are injected outdoors at night. The following enemies receive a 1.1x spawn multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy and Locker. |
| Scrap Spawn Effects:  | Shy Guy Paintings and Slenderman Pages have a 1.5x spawn multiplier. |
| Interior Spawn Effects:  | The Mansion, Gothic Monastery, SDM Foyer, SDM Basement, Flesh, Raven Manor, and Cabin are injected into moons with high weights. |
| Strategy:  | Hallowed's main noticeable effect are the Skull-traps outside. They are extremely oppressive, only giving 1 warning to players that come near, before lunging at them with an instakill bite the next time a player comes near, regardless of who it is. It is strongly advised to stay far away from them and make a note of where they are so you don't stumble into them on accident. They can be briefly sprinted past, but this shouldn't be done too often as the cooldown on their instakill bite may not have reset yet, resulting in them instantly biting a player that tries it too soon. The second effect of Hallowed is the addition of spooky enemies and more spooky interiors indoors. In general, these enemies are deadlier, but the interiors are also decently profitable, effectively shifting any moon into feeling more like a "Mansion" moon in terms of difficulty and enemy variety paired with the interiors. Like Rainy, Hallowed is hardest to deal with on moons with very restrictive outdoors areas (Like Espira), as the chances a skulltrap will spawn blocking a key chokepoint is more likely. Hallowed is less impactful on latergame moons and moons that already have spooky interiors, effectively acting as a free scrap value bonus. |
| Images:  | Hallowed Weather. The sky is a much darker purple, more pumpkins spawn, patches of straw can be found on the floor, and there is random candles and skulltraps placed outside. <br> <img src="WeatherScreenshots/HallowedWeather.jpg" width="720"> <br> A skulltrap lying dormant. <br> <img src="WeatherScreenshots/HallowedWeather1.jpg" width="720"> <br> A skulltrap detecting a player nearby. <br> <img src="WeatherScreenshots/HallowedWeather2.jpg" width="720"> <br> The skulltrap lunging at the player. <br> <img src="WeatherScreenshots/HallowedWeather3.jpg" width="720"> <br> An Arachnohead (Spider Reskin) found indoors, one of the enemies exclusive to this Weather. <br> <img src="WeatherScreenshots/HallowedWeather4.jpg" width="720"> <br> |

</details>

<details>
<summary><img src="MajoraMoonIcon.png" width="24" align="left">Majora Moon</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Majora Moon <br> <img src="MajoraMoonIcon.png" width="32" align="middle"> <br> |
| Mod:  | Legend Weathers |
| Danger Level:  | Very high |
| Danger Level Modifier: | 0.5 |
| Scrap Value:  | 1.7x |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | A giant Majora Moon is in the sky, which draws closer, eventually crashing into the moon, ending the trip and killing all players not inside the ship and Causing the ship to leave. The world's fog is also cleared up by the Majora moon as soon as the ship lands, increasing visibility. |
| Enemy Spawn Effects:  | N/A |
| Scrap Spawn Effects:  | A Majora Mask scrap is guaranteed to spawn indoors somewhere. Moon Tears periodically fall from the sky outside. |
| Interior Spawn Effects:  | The Raven Manor, SCP and ACF interiors are injected with fair weights. |
| Strategy:  | When a Majora Moon is active, the moon is effectively on a time limit. Players need to focus on looting as quickly and efficiently as possible. As it approaches the final 3 minutes before impact, a timer will appear. This timer is innaccurate, as the ship will leave around 10s prior to hitting 0, making it shorter than expected. Moon Tears occasionally spawn outside, signalled by a whoosing noise and impact sound, and being met with a bright blue/green light. To maximise profit, these should also be collected alongside all the loot indoors, although this may be difficult. The very high scrap value on this weather also makes the Apparatus, Enemy Bodies, Crates/Safes and Beehives/Sapsucker Eggs more profitable, though again collecting these on top of everything else quickly is very difficult. A Majora Mask can also be found indoors, which has a very high value (Higher than Apparatus), but picking it up immediately speeds up the Majora Moon outside, so it's recommended to take last (After Apparatus), and preferably with a method to get back to the ship quickly (Like with a Dice). Taking the mask too late however will effectively cause the moon to instantly crash. Avoid holding the mask in front of you, as this can cause it to accidentally be placed on your face like a Tragedy/Comedy mask, which will spawn a very powerful Mimic and make you lose the scrap. |
| Images:  | Majora Moon Weather. The world's fog has largely been cleared, being very noticeable on naturally Foggy moons such as Rend. <br> <img src="WeatherScreenshots/MajoraWeather.jpg" width="720"> <br> The Majora Moon itself at the start of the day, far away in the sky but gradually drawing near. <br> <img src="WeatherScreenshots/MajoraWeather1.jpg" width="720"> <br> The Majora's Mask scrap found indoors. <br> <img src="WeatherScreenshots/MajoraWeather2.jpg" width="720"> <br> Some Moon Tears found outside. <br> <img src="WeatherScreenshots/MajoraWeather3.jpg" width="720"> <br> The moon is now much closer, and a timer has appeared due to how close it is. <br> <img src="WeatherScreenshots/MajoraWeather4.jpg" width="720"> <br> The Moon right before impact. The ship has already begun to leave. <br> <img src="WeatherScreenshots/MajoraWeather5.jpg" width="720"> <br> |

</details>

<details>
<summary>(Special Weathers)</summary>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left"> <img src="EclipsedIcon.png" width="24" align="left">Foggy + Eclipsed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Eclipsed <br> <img src="FoggyIcon.png" width="32" align="middle"> <img src="EclipsedIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | Very High |
| Danger Level Modifier: | 1.3 |
| Scrap Value:  | 1.6x |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | N/A |
| World Effects:  | Fog covers the landscape, impairing vision of players and slightly that of enemies. A minor fog appears indoors as well. Every single enemy spawn cycle, 1 extra enemy is spawned (this amount increases on latergame moons) |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside, and Dogs are injected indoors slightly. CountryRoadsCreatures have a 1.5x spawn multiplier. The following enemies get a 1.1x spawn Multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy, Locker |
| Scrap Spawn Effects:  | Weapons (Toma Hop, Brrreaker, The Cirnonium Spear, Marrow Splitter, Chainsaw, Bid Red Button, Stop sign, Yield sign, Homemade flashbang, Stun baton, Chammer and Mole Digger) have a 2x spawn rate. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | These 2 weathers have a simple but effective synergy, where the reduced visibility amplifies the danger from the outside enemies. The guaranteed spawns indoors combined with the boosted spawn rates of "spooky" enemies also synergises really well. |

</details>

<details>
<summary><img src="BlackoutIcon.png" width="24" align="left"> <img src="SolarFlareIcon.png" width="16" align="left">Blackout + Solar Flare</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout + Solar Flare <br> <img src="BlackoutIcon.png" width="32" align="middle"> <img src="SolarFlareIcon.png" width="24" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | Extreme |
| Danger Level Modifier: | 1 |
| Scrap Value:  | 1.7x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter: | Cannot appear on Desolation |
| World Effects:  | Almost all lights are off outside the ship including inside, and the environment is naturally much darker than normal, to the point of being impossible to navigate without a flashlight (assuming you aren't using cheaty brightness settings). Electronics malfunction. Batteries drain faster outside, security doors toggle open/shut randomly, turrets randomly go berserk, lights flicker in the facility, the ship monitor screen is distorted, and walkie audio is garbled. Teleporters may also malfunction, and Old Birds may awake or shut off at random. An Aurora effect can be seen in the sky. The severity of the solar flare is random and announced at the start of the day. |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside. The following enemies have a 1.5x spawn multiplier: CountryRoadsCreature, Shy guy, Barber, Coilhead, Rolling Giant, Aloe, Bracken. No robot enemies (Besides Old Birds) can spawn (So no Jimothys, Janitors, Nancys, Peacekeepers or Lockers). |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | These weathers have a very strong synergy, as Blackout demands the use of flashlights (especially when outdoors), whilst the Solar Flare makes batteries drain much faster outside. This combo makes it strongly advisable to never visit moons where you have to travel a long distance to reach the entrance, as too much battery drain will make it unplayable. |

</details>

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left"> <img src="BlackoutIcon.png" width="24" align="left">Eclipsed + Blackout</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Blackout <br> <img src="EclipsedIcon.png" width="32" align="middle"> <img src="BlackoutIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | Extreme |
| Danger Level Modifier: | 1.3 |
| Scrap Value:  | 1.7x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type: | Combined |
| Moon Filter:  | N/A |
| World Effects:  | Every single enemy spawn cycle, 1 extra enemy is spawned (this amount increases on latergame moons). Almost all lights are off outside the ship including inside, and the environment is naturally much darker than normal, to the point of being impossible to navigate without a flashlight (assuming you aren't using cheaty brightness settings). |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside and Dogs are injected inside slightly. The following enemies have a 1.5x spawn multiplier: CountryRoadsCreature, Shy guy, Barber, Locker, Coilhead, Rolling Giant, Aloe, Bracken. |
| Scrap Spawn Effects:  | Weapons (Toma Hop, Brrreaker, The Cirnonium Spear, Marrow Splitter, Chainsaw, Bid Red Button, Stop sign, Yield sign, Homemade flashbang, Stun baton, Chammer and Mole Digger) have a 2x spawn rate. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | These weathers have a strong but simple synergy, where the immediate enemy spawns paired with a blackout being in effect makes it hard to spot the first wave of enemies that spawn in, making it much easier to get attacked by outside entities at the start, as well as just making any trips back and forth outside more dangerous. Inside, the weathers still synergise in a similar where, where the reduced visibilty without a flashlight makes many enemies much more effective. |

</details>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left"><img src="BlackoutIcon.png" width="24" align="left">Foggy + Blackout</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Blackout <br> <img src="FoggyIcon.png" width="32" align="middle"> <img src="BlackoutIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | Very High |
| Danger Level Modifier: | 1 |
| Scrap Value:  | 1.7x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Desolation |
| World Effects:  | Fog covers the landscape, impairing vision of players and slightly that of enemies. A minor fog appears indoors as well. Almost all lights are off outside the ship including inside, and the environment is naturally much darker than normal, to the point of being impossible to navigate without a flashlight (assuming you aren't using cheaty brightness settings). |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside. The following enemies have a 1.5x spawn multiplier: CountryRoadsCreature, Shy guy, Barber, Coilhead, Rolling Giant, Aloe, Bracken. The following enemies get a 1.1x spawn Multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy, Locker. |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | These weathers have a hidden strong synergy, where fog makes flashlights much less effective due to obscuring the vision even more. This pairs nastily with Blackout, where a flashlight is needed to see outside. This means that even with a flashlight, visibility will always be heavily reduced, meaning players need to have the moon layout memorised, and they m,ust be very careful to avoid any enemies. |

</details>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left"><img src="SolarFlareIcon.png" width="16" align="left">Foggy + Solar Flare</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Solar Flare <br> <img src="FoggyIcon.png" width="32" align="middle"> <img src="SolarFlareIcon.png" width="23" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | Medium |
| Danger Level Modifier: | 0.9 |
| Scrap Value:  | 1.4x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | N/A |
| World Effects:  | Fog covers the landscape, impairing vision of players and slightly that of enemies. A minor fog appears indoors as well. Electronics malfunction. Batteries drain faster outside, security doors toggle open/shut randomly, turrets randomly go berserk, lights flicker in the facility, the ship monitor screen is distorted, and walkie audio is garbled. Teleporters may also malfunction, and Old Birds may awake or shut off at random. An Aurora effect can be seen in the sky. The severity of the solar flare is random and announced at the start of the day. |
| Enemy Spawn Effects:  | No robot enemies (Besides Old Birds) can spawn (So no Jimothys, Janitors, Nancys, Peacekeepers or Lockers). The following enemies get a 1.1x spawn Multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy.|
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | There isn't much synergy between Solar Flare and Foggy weather, as flashlights are not very effective in fog, so they would be turned off when outside, which is when the solar flare takes effect against battery-related items.  |

</details>

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left"><img src="SolarFlareIcon.png" width="16" align="left">Eclipsed Flare</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed Flare <br> <img src="EclipsedIcon.png" width="32" align="middle"> <img src="SolarFlareIcon.png" width="24" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Extreme |
| Danger Level Modifier: | 1.3 |
| Scrap Value:  | 1.8x |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type: | Combined |
| Moon Filter:  | N/A |
| World Effects:  | Every single enemy spawn cycle, 1 extra enemy is spawned (this amount increases on latergame moons). Electronics malfunction. Batteries drain faster outside, security doors toggle open/shut randomly, turrets randomly go berserk, lights flicker in the facility, the ship monitor screen is distorted, and walkie audio is garbled. Teleporters may also malfunction, and Old Birds may awake or shut off at random. An Aurora effect can be seen in the sky. The severity of the solar flare is random and announced at the start of the day. |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside and Dogs are injected inside slightly. The following enemies have a 1.5x spawn multiplier: CountryRoadsCreature, Shy guy, Barber, Coilhead, Rolling Giant, Aloe, Bracken. No robot enemies (Besides Old Birds) can spawn (So no Jimothys, Janitors, Nancys, Peacekeepers or Lockers). |
| Scrap Spawn Effects:  | Weapons (Toma Hop, Brrreaker, The Cirnonium Spear, Marrow Splitter, Chainsaw, Bid Red Button, Stop sign, Yield sign, Homemade flashbang, Stun baton, Chammer and Mole Digger) have a 2x spawn rate. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | These weathers have a slight synergy, as the Solar Flare makes batteries drain faster outside, but the presence of immediate enemies thanks to Eclipsed means players may need to take their time outside to avoid enemies such as Forest Giants / Eyeless Dogs, wasting more time and battery life. |

</details>

<details>
<summary><img src="BlackoutIcon.png" width="24" align="left"><img src="MajoraMoonIcon.png" width="24" align="left">Blackout + Majora</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout + Majora <br> <img src="BlackoutIcon.png" width="32" align="middle"> <img src="MajoraMoonIcon.png" width="32" align="middle"> <br> |
| Mod:  | WeatherTweaks |
| Danger Level:  | Extreme |
| Danger Level Modifier: | 1 |
| Scrap Value:  | 1x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Desolation |
| World Effects:  | Almost all lights are off outside the ship including inside, and the environment is naturally much darker than normal, to the point of being impossible to navigate without a flashlight (assuming you aren't using cheaty brightness settings). A giant Majora Moon is in the sky, which draws closer, eventually crashing into the moon, ending the trip and killing all players not inside the ship and Causing the ship to leave. The world's fog is also cleared up by the Majora moon as soon as the ship lands, increasing visibility. |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside. The following enemies have a 1.5x spawn multiplier: CountryRoadsCreature, Shy guy, Locker, Barber, Coilhead, Rolling Giant, Aloe, Bracken |
| Scrap Spawn Effects:  | A Majora Mask scrap is guaranteed to spawn indoors somewhere. Moon Tears periodically fall from the sky outside.  |
| Interior Spawn Effects:  | The Raven Manor, SCP and ACF interiors are injected with fair weights. |
| Strategy:  | Having no visiblity without a flashlight creates a strong synergy with Majora Moon, since whilst players may want to carefully conserve their battery life and therefore take their time when looting to look for hazards/enemies, they are also incentivised to loot as quickly as possible. The blackout also makes locating Crates/Safes, Beehives and Sapsuckers take longer, which may be time that cannot be afforded during this weather. |

</details>

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left"><img src="MajoraMoonIcon.png" width="24" align="left">Eclipsed + Majora</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Majora <br> <img src="EclipsedIcon.png" width="32" align="middle"> <img src="MajoraMoonIcon.png" width="32" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Extreme |
| Danger Level Modifier: | 1.3 |
| Scrap Value:  | 1x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | N/A |
| World Effects:  | Every single enemy spawn cycle, 1 extra enemy is spawned (this amount increases on latergame moons). A giant Majora Moon is in the sky, which draws closer, eventually crashing into the moon, ending the trip and killing all players not inside the ship and Causing the ship to leave. The world's fog is also cleared up by the Majora moon as soon as the ship lands, increasing visibility. |
| Enemy Spawn Effects:  | CountryRoadsCreatures are injected outside and Dogs are injected inside slightly. The following enemies have a 1.5x spawn multiplier: CountryRoadsCreature, Shy guy, Barber, Lockers, Coilhead, Rolling Giant, Aloe, Bracken. |
| Scrap Spawn Effects:  | Weapons (Toma Hop, Brrreaker, The Cirnonium Spear, Marrow Splitter, Chainsaw, Bid Red Button, Stop sign, Yield sign, Homemade flashbang, Stun baton, Chammer and Mole Digger) have a 2x spawn rate. A Majora Mask scrap is guaranteed to spawn indoors somewhere. Moon Tears periodically fall from the sky outside.  |
| Interior Spawn Effects:  | The Raven Manor, SCP and ACF interiors are injected with fair weights. |
| Strategy:  | The immediate presence of enemies combined with the Majora Moon creates a very strong combo, as many outside enemies demand players take their time to avoid them (Such as Forest Giants and Eyeless Dogs), which is time you may not be able to afford when trying to loot as quickly as possible. Normally during Majora Moon, little to no outside enemies are ever encountered as players leave much earlier in the day, so having to deal with them now makes tasks like collecting Moon Tears much more tricky than usual. The indoor enemies also make looting and finding the Majora Mask / Apparatus take longer. |

</details>

<details>
<summary><img src="BlackoutIcon.png" width="24" align="left"><img src="ForsakenIcon.png" width="24" align="left">Blackout + Forsaken</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout + Forsaken <br> <img src="BlackoutIcon.png" width="32" align="middle"> <img src="ForsakenIcon.png" width="32" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Very High |
| Danger Level Modifier: | 1.3 |
| Scrap Value:  | 1.6x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Desolation |
| World Effects:  | Almost all lights are off outside the ship including inside, and the environment is naturally much darker than normal, to the point of being impossible to navigate without a flashlight (assuming you aren't using cheaty brightness settings). New spooky enemies are forced into the spawns for the moon. A minor red fog, rain effect and unique music is present outside, along with puddles of blood (purely visual). |
| Enemy Spawn Effects:  | Dogs are injected indoors, and CountryRoadsCreatures are injected outdoors at night. The following enemies receive a 1.1x spawn multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy and Locker. New enemy reskins are injected inside: Floating Head (Bracken) and Emma (Ghost Girl). The following enemies have a 1.5x spawn multiplier: CountryRoadsCreature, Shy guy, Locker, Barber, Coilhead, Rolling Giant, Aloe, Bracken |
| Scrap Spawn Effects:  | Shy Guy Paintings have a 1.5x spawn multiplier, and Slenderman Pages have a 6x spawn multiplier |
| Interior Spawn Effects:  | N/A |
| Strategy:  | The weathers have a slight synergy, where the reduced visibility makes all the enemies that can spawn indoors and outdoors a bit more difficult to deal with, but otherwise each downside from the weathers is rather self-contained. |

</details>

<details>
<summary><img src="BlackoutIcon.png" width="24" align="left"><img src="HallowedIcon.png" width="24" align="left">Blackout + Hallowed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout + Hallowed <br> <img src="BlackoutIcon.png width="32" align="middle"> <img src="HallowedIcon.png width="32" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Very High |
| Danger Level Modifier: | 1.3 |
| Scrap Value:  | 1.65x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | Cannot appear on Desolation |
| World Effects:  | Almost all lights are off outside the ship including inside, and the environment is naturally much darker than normal, to the point of being impossible to navigate without a flashlight (assuming you aren't using cheaty brightness settings). Skull-traps spawn outside in random spots. A minor fog and dark lighting are adding outside, along with some floating candles. |
| Enemy Spawn Effects:  | Dogs, Arachnoheads, Creakers and Corpsecrawlers are injected indoors, and CountryRoadsCreatures are injected outdoors at night. The following enemies receive a 1.1x spawn multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy and Locker. The following enemies have a 1.5x spawn multiplier: CountryRoadsCreature, Shy guy, Locker, Barber, Coilhead, Rolling Giant, Aloe, Bracken |
| Scrap Spawn Effects:  | Shy Guy Paintings and Slenderman Pages have a 1.5x spawn multiplier  |
| Interior Spawn Effects:  | The Mansion, Gothic Monasterym, SDM Foyer, SDM Basement, Flesh, Raven Manor, and Cabin are injected into moons with high weights. |
| Strategy:  | These weathers have a rather strong synergy, as visibility is very important for avoiding the skulltraps outside, which then becomes a problem with how dark everything is without a flashlight. Players cannot run blindly in the direction of an entrance unless they are certain there is no skulltrap along that path, meaning they will need to waste more flashlight battery outside before even getting indoors. |

</details>

<details>
<summary><img src="MajoraMoonIcon.png" width="24" align="left"><img src="EarthquakesIcon.png" width="24" align="left">Majora + Earthquakes</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Majora + Earthquakes <br> <img src="MajoraMoonIcon.png" width="32" align="middle"> <img src="EarthquakesIcon.png" width="32" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Very High |
| Danger Level Modifier: | 0.8 |
| Scrap Value:  | 1.85x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | Periodically rocks fall down at set spots indoors, dealing heavy damage to players caught underneath. It is signalled by a screen shake, rumbling sound and dust particles. A giant Majora Moon is in the sky, which draws closer, eventually crashing into the moon, ending the trip and killing all players not inside the ship and Causing the ship to leave. The world's fog is also cleared up by the Majora moon as soon as the ship lands, increasing visibility. |
| Enemy Spawn Effects:  | Worms are injected indoors, and have a 3x spawn multiplier. |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | The Raven Manor, SCP and ACF interiors are injected with fair weights. |
| Strategy:  | The weathers only have a slight synergy, where the counterplay to Earthquakes is to be patient indoors and adjust where you are standing to avoid the boulders falling down, but this works against you trying to loot as quickly as possible. |

</details>

<details>
<summary><img src="MeteorShowerIcon.png" width="24" align="left"><img src="EarthquakesIcon.png" width="24" align="left">Meteor Shower + Earthquakes</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Meteor Shower + Earthquakes <br> <img src="MeteorShowerIcon.png" width="32" align="middle"> <img src="EarthquakesIcon.png" width="32" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Extreme |
| Danger Level Modifier: | 1.8 |
| Scrap Value:  | 1.6x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | Combined |
| Moon Filter:  | N/A |
| World Effects:  | Periodically rocks fall down at set spots indoors, dealing heavy damage to players caught underneath. It is signalled by a screen shake, rumbling sound and dust particles. Meteors rain down over the course of the day, insta-killing players hit by them directly as well as doing AoE damage, and leaving behind fire which damages players overtime in it. The explosions affect enemies, but not the fire. Meteors can strike entrances or directly into the ship. After around 5:30pm, the meteors stop raining down. |
| Enemy Spawn Effects:  | Worms are injected indoors, and have a 3x spawn multiplier. Bees, Boom Birds, Manticoils, Roaming Locusts, Cutieflys, Nemos, Redwood Giants and Baboon Hawks won't spawn. -3 Outdoor and Daytime power, +6 indoor power. |
| Scrap Spawn Effects:  | Gems will spawn outside from destroyed meteors. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | These weathers have a slight synergy, where Meteor Shower demands players stay inside for the duration so avoid the meteors, yet instead is where the Earthquakes take effct. As the Earthquakes are more predictable and generally less deadly than the meteors, it makes more sense to stay indoors and just fine a safe spot to avoid the falling rocks rather than go outside. |

</details>

<details>
<summary><img src="MeteorShowerIcon.png" width="24" align="left"><img src="ToxicSmogIcon.png" width="24" align="left">Toxic Meteors</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Toxic Meteors <br> <img src="MeteorShowerIcon.png" width="32" align="middle"> <img src="ToxicSmogIcon.png" width="32" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Very High |
| Danger Level Modifier: | 1.8 |
| Scrap Value:  | 1.6x  |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | Progressing |
| Moon Filter:  | N/A |
| World Effects:  | First, Meteors rain down over the course of the day, insta-killing players hit by them directly as well as doing AoE damage, and leaving behind fire which damages players overtime in it. The explosions affect enemies, but not the fire. Meteors can strike entrances or directly into the ship. After around 5:30pm, the meteors stop raining down. Then halfway through the day when the Meteors stop, a thick fog very similar to Foggy appears, except it is green and there is pockets of a thicker, darker gas that damages players overtime and visually gives them the TZP effect. These gas pockets spawn indoors as well as outdoors. Enemies are unaffected.  |
| Enemy Spawn Effects:  | Bees, Boom Birds, Manticoils, Roaming Locusts, Cutieflys, Nemos, Redwood Giants and Baboon Hawks won't spawn. -3 Outdoor and Daytime power, +6 indoor power. |
| Scrap Spawn Effects:  | Gems will spawn outside from destroyed meteors. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | This weather is slightly worse than a normal meteor shower, as less meteors will rain down which results in less gems to collect afterwards, though it does mean you can bring items back safely earlier in the day. The Toxic clouds spawned afterwards also make locating the gems more difficult, and make the extra enemies that spawn indoors harder to deal with. |

</details>

<details>
<summary><img src="MeteorShowerIcon.png" width="24" align="left">Mini Meteor Shower</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Mini Meteor Shower <br> <img src="MeteorShowerIcon.png" width="32" align="middle"> <br> |
| Mod:  | ZetasPackCustomisations |
| Danger Level:  | Medium |
| Danger Level Modifier: | 1.65 |
| Scrap Value:  | 1.2x |
| Category: | Random Event |
| Primary weather of Category?  | No |
| Special Weather Type:  | Progressing |
| Moon Filter:  | N/A |
| World Effects:  | Temporarily, meteors rain down over the course of the day, insta-killing players hit by them directly as well as doing AoE damage, and leaving behind fire which damages players overtime in it. The explosions affect enemies, but not the fire. Meteors can strike entrances or directly into the ship. After around 5:30pm, the meteors stop raining down. |
| Enemy Spawn Effects:  | -3 Outdoor and Daytime power, +6 indoor power. |
| Scrap Spawn Effects:  | Gems will spawn outside from destroyed meteors. |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Since the Meteor shower is so brief, not many gems will spawn, but it also means there is a wider window to bring other loot back to the ship. The outside spawns are not affected by the weather being present either, meaning enemies that usually don't spawn during a meteor shower may spawn and then be subsequently killed by them, yielding more profit. |

</details>

</details>

***