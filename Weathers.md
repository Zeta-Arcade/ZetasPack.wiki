# Weather Basics

Here is the format for each weather table, and what each value means
| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | The name of the weather + Icon |
| Mod:  | What mod it comes from, or if it is from vanilla  |
| Danger Level:  | A very rough, quick assessment of how dangerous the weather is  |
| Scrap Value:  | What the value of scraps are multiplied by when found on this weather, or if the amount of scraps is modified.  |
| Category:  | What type of weather it is. Weathers can be either be "Clear", "Wet", "Hot", "Cold", or "Random Events". In most cases, after each moon trip, Weather has a 70% chance to change to another of the same category (E.g. Snowfall --> Blizzard, so a Cold Weather to another Cold Weather), and a 25% chance to change to a new Category (E.g. Snowfall --> Rainy, so a Cold Weather to a Wet Weather). Random Events are the exception, where it is a 5% chance at anytime to change to a Random Event Weather, and from there it is a 50-50 chance to either be another Random Event or go back to being Clear. Clear Category Weathers can change to any other Category (Hot, Cold or Wet), but Hot + Cold can only turn into Wet, and Wet can only turn back to Clear. |
| Primary weather of Category?  | If true, that means whenever a Weather swaps to this Category, this Weather will always be the first one chosen. For example, if we have Heatwave (A Hot Weather) and roll the 25% chance to change to a Wet Weather, Rainy will be chosen as it is the Primary Weather of the Wet Weathers. After that, other Wet Weathers can roll, such as Stormy. Because of this, you can never roll Heatwave --> Stormy for example, it would have to go Heatwave --> Rainy --> Stormy|
| Special Weather Type:  | If it is a Combined or Progressing Weather. If it is a combined weather, it means multiple other weather effects are present at the same time. If it is a progressing weather, it means the weather is a combo of weathers that changes over the course of the day. Otherwise, it is just a Normal weather. |
| Moon Filter:  | What moons the weather can/can't appear on  |
| World Effects:  | What the Weather actually does to the world |
| Enemy Spawn Effects:  | How Enemy spawns are affected by the Weather  |
| Scrap Spawn Effects:  | How Scrap spawns are affected by the Weather |
| Interior Spawn Effects:  | How Interior spawns are affected by the Weather  |
| Strategy:  | My own analysis of how best to play around and utilise the Weather to make as much profit as possible and avoid danger |
| Images:  | Associated images of the Weather |

Here is a diagram showing the Weather Categories, and how Weather progresses between them: 
<img width="1016" height="787" alt="NewWeather drawio" src="https://github.com/user-attachments/assets/fae5aa44-405e-4003-8a46-eadd9944fddd" />

Key Notes: 
- Not all weathers are weighted equally in each category. Generally speaking, deadlier/extreme weathers are rarer in each category, whereas more mild ones are more common. 
- Some weathers shift the odds in favour of others more in that category, such as Majora Moon having a higher chance of being followed up on by Meteor Shower than anything else in that category
- Since some moons blacklist certain weathers, the odds are not adjusted automatically, which can lead to some inaccuracies. For example, Snowy Moons do not support "Hot" weathers, and so really the odds on "Clear" weather becoming either "Cold" or "Wet" is higher than average, as the "Hot" weathers are removed from the pool.  The percentages shown above are only accurate if the moon supports all the weathers shown.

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
| Images:  | N/A |

</details>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left">Foggy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy <br> <img src="FoggyIcon.png" width="32" align="middle"> <br> |
| Mod:  | Vanilla  |
| Danger Level:  | Low  |
| Scrap Value:  | 1.3x  |
| Category:  | Clear |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Arcadia |
| World Effects:  | Fog covers the landscape, impairing vision of players and slightly that of enemies |
| Enemy Spawn Effects:  | The following enemies get a 1.1x spawn Multiplier: Ghost Girl, Mistress, Manor Lord, Cabinet, Rabbit Magician, Butler, Barber, CountryRoadsCreature, Shy Guy, Locker  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | Fog should be avoided as much as possible on moons that players are unfamiliar with the layout of unless they have a map open or else it is very easy to get lost, wasting time and increasing the chance of falling into danger or into enemies. Fog multiplies the danger from outside enemies, bees, quicksand etc. as you have less time to react to them. Fog does not fully impair the vision of enemies like Giants, making it more in the enemies' favour. Fog is less impactful on smaller moons due to less distance needed to travel in the fog. a Foghorn item can be bought from the store on Oxyde, which clears all the fog as well. |
| Images:  | N/A |

</details>

<details>
<summary><img src="CloudyIcon.png" width="24" align="left">Cloudy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Cloudy <br> <img src="CloudyIcon.png" width="32" align="middle"> <br> |
| Mod:  | MrovWeathers  |
| Danger Level:  | None  |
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
| Images:  | N/A |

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
| Danger Level:  | None  |
| Scrap Value:  | 1x  |
| Category:  | Clear |
| Primary weather of Category?  | No |
| Special Weather Type:  | N/A |
| Moon Filter:  | Cannot appear on Maritopia |
| World Effects:  | N/A |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A|
| Strategy:  | The default weather. No conditions are in effect, but is also the least profitable weather as a result. |
| Images:  | N/A |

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
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="FloodedIcon.png" width="24" align="left">Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Flooded <br> <img src="FloodedIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left">Stormy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy <br> <img src="StormyIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="HurricaneIcon.png" width="24" align="left">Hurricane</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Hurricane <br> <img src="HurricaneIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="TornadoIcon.png" width="24" align="left">Tornado</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Tornado <br> <img src="TornadoIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary>(Special Weathers)</summary>

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left"><img src="FloodedIcon.png" width="24" align="left">Eclipsed + Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Flooded <br> <img src="EclipsedIcon.png" width="32" align="middle"> <img src="FloodedIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left"><img src="RainyIcon.png" width="16" align="left">Eclipsed + Rainy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Rainy <br> <img src="EclipsedIcon.png" width="32" align="middle"> <img src="RainyIcon.png" width="24" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left"><img src="FloodedIcon.png" width="24" align="left">Foggy + Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Flooded <br> <img src="FoggyIcon.png" width="32" align="middle"> <img src="FloodedIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left"><img src="RainyIcon.png" width="16" align="left">Foggy + Rainy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Rainy <br> <img src="FoggyIcon.png" width="32" align="middle"> <img src="RainyIcon.png" width="24" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left"><img src="FloodedIcon.png" width="24" align="left">Stormy + Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Flooded <br> <img src="StormyIcon.png" width="24" align="middle"> <img src="FloodedIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left"> <img src="RainyIcon.png" width="16" align="left">Stormy + Rainy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Rainy <br> <img src="StormyIcon.png" width="24" align="middle"> <img src="RainyIcon.png" width="24" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left"><img src="RainyIcon.png" width="16" align="left"><img src="EclipsedIcon.png" width="24" align="left">Stormy + Rainy + Eclipsed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Rainy + Eclipsed <br> <img src="StormyIcon" width="32" align="middle"> <img src="RainyIcon.png" width="24" align="middle"> <img src="EclipsedIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left"><img src="RainyIcon.png" width="16" align="left"><img src="FloodedIcon.png" width="24" align="left">Stormy + Rainy + Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Rainy + Flooded <br> <img src="StormyIcon.png" width="24" align="middle"> <img src="RainyIcon.png" width="24" align="middle"> <img src="FloodedIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left"><img src="RainyIcon.png" width="16" align="left"><img src="FloodedIcon.png" width="24" align="left"><img src="EclipsedIcon.png" width="24" align="left">Stormy + Rainy + Flooded + Eclipsed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Rainy + Flooded + Eclipsed <br> <img src="StormyIcon.png" width="24" align="middle"> <img src="RainyIcon.png" width="24" align="middle"> <img src="FloodedIcon.png" width="32" align="middle"> <img src="EclipsedIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="RainyIcon.png" width="16" align="left"><img src="BlackoutIcon.png" width="24" align="left">Rainy + Blackout</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Rainy + Blackout <br> <img src="RainyIcon.png" width="24" align="middle"> <img src="BlackoutIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left"><img src="SolarFlareIcon.png" width="16" align="left">Stormy + Solar Flare</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Solar Flare <br> <img src="StormyIcon.png" width="24" align="middle"><img src="SolarFlareIcon.png" width="24" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="StormyIcon.png" width="16" align="left">Risk of Rain</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Risk of Rain <br> <img src="StormyIcon.png" width="24" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="HurricaneIcon.png" width="24" align="left">Risk of Rain 2</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Risk of Rain 2 <br> <img src="HurricaneIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="FloodedIcon.png" width="24" align="left">Flash Flood</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Flash Flood <br> <img src="FloodedIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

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
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="HeatwaveIcon.png" width="24" align="left">Heatwave</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Heatwave <br> <img src="HeatwaveIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary>(Special Weathers)</summary>

<details>
<summary><img src="HeatwaveIcon.png" width="24" align="left"><img src="MajoraMoonIcon.png" width="24" align="left">Heatwave + Majora</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Heatwave + Majora <br> <img src="HeatwaveIcon.png" width="32" align="middle"> <img src="MajoraMoonIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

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
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="BlizzardIcon.png" width="24" align="left">Blizzard</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blizzard <br> <img src="BlizzardIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary>(Special Weathers)</summary>

<details>
<summary><img src="BlackoutIcon.png" width="24" align="left"> <img src="SnowfallIcon.png" width="24" align="left"> Blackout + Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout + Snowfall <br> <img src="BlackoutIcon.png" width="32" align="middle"> <img src="SnowfallIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left"> <img src="SnowfallIcon.png" width="24" align="left">Eclipsed + Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Snowfall <br> <img src="EclipsedIcon.png" width="32" align="middle"> <img src="SnowfallIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="SnowfallIcon.png" width="24" align="left"><img src="SolarFlareIcon.png" width="16" align="left">Aurora Borealis</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Aurora Borealis <br> <img src="SnowfallIcon.png" width="32" align="middle"> <img src="SolarFlareIcon.png" width="24" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left"><img src="SnowfallIcon.png" width="24" align="left">Foggy + Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Snowfall <br> <img src="FoggyIcon.png" width="32" align="middle"><img src="SnowfallIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="BlizzardIcon.png" width="24" align="left"><img src="SnowfallIcon.png" width="24" align="left">Blizzard > Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blizzard > Snowfall <br> <img src="BlizzardIcon.png" width="32" align="middle"> <img src="SnowfallIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="SnowfallIcon.png" width="24" align="left"><img src="BlizzardIcon.png" width="24" align="left">Snowfall > Blizzard</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Snowfall > Blizzard <br> <img src="SnowfallIcon" width="32" align="middle"> <img src="BlizzardIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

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
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="EarthquakesIcon.png" width="24" align="left">Earthquakes</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Earthquakes <br> <img src="EarthquakesIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="SolarFlareIcon.png" width="16" align="left">Solar Flare</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Solar Flare <br> <img src="SolarFlareIcon.png" width="24" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="BlackoutIcon.png" width="24" align="left">Blackout</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout <br> <img src="BlackoutIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="ToxicSmogIcon.png" width="24" align="left">Toxic Smog</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Toxic Smog <br> <img src="ToxicSmogIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="MeteorShowerIcon.png" width="24" align="left">Meteor Shower</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Meteor Shower <br> <img src="MeteorShowerIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="BloodyNightIcon.png" width="24" align="left">Bloody Night</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Bloody Night <br> <img src="BloodyNightIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="ForsakenIcon.png" width="24" align="left">Forsaken</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Forsaken <br> <img src="ForsakenIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="HallowedIcon.png" width="24" align="left">Hallowed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Hallowed <br> <img src="HallowedIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="MajoraMoonIcon.png" width="24" align="left">Majora Moon</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Majora Moon <br> <img src="MajoraMoonIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary>(Special Weathers)</summary>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left"> <img src="EclipsedIcon.png" width="24" align="left">Foggy + Eclipsed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Eclipsed <br> <img src="FoggyIcon.png" width="32" align="middle"> <img src="EclipsedIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="BlackoutIcon.png" width="24" align="left"> <img src="SolarFlareIcon.png" width="16" align="left">Blackout + Solar Flare</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout + Solar Flare <br> <img src="BlackoutIcon.png" width="32" align="middle"> <img src="SolarFlareIcon.png" width="24" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left"> <img src="BlackoutIcon.png" width="24" align="left">Eclipsed + Blackout</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Blackout <br> <img src="EclipsedIcon.png" width="32" align="middle"> <img src="BlackoutIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left"><img src="BlackoutIcon.png" width="24" align="left">Foggy + Blackout</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Blackout <br> <img src="FoggyIcon.png" width="32" align="middle"> <img src="BlackoutIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="FoggyIcon.png" width="24" align="left"><img src="SolarFlareIcon.png" width="16" align="left">Foggy + Solar Flare</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Solar Flare <br> <img src="FoggyIcon.png" width="32" align="middle"> <img src="SolarFlareIcon.png" width="23" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left"><img src="SolarFlareIcon.png" width="16" align="left">Eclipsed Flare</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed Flare <br> <img src="EclipsedIcon.png" width="32" align="middle"> <img src="SolarFlareIcon.png" width="24" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="BlackoutIcon.png" width="24" align="left"><img src="MajoraMoonIcon.png" width="24" align="left">Blackout + Majora</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout + Majora <br> <img src="BlackoutIcon.png" width="32" align="middle"> <img src="MajoraMoonIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="EclipsedIcon.png" width="24" align="left"><img src="MajoraMoonIcon.png" width="24" align="left">Eclipsed + Majora</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Majora <br> <img src="EclipsedIcon.png" width="32" align="middle"> <img src="MajoraMoonIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="BlackoutIcon.png" width="24" align="left"><img src="ForsakenIcon.png" width="24" align="left">Blackout + Forsaken</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout + Forsaken <br> <img src="BlackoutIcon.png" width="32" align="middle"> <img src="ForsakenIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="BlackoutIcon.png" width="24" align="left"><img src="HallowedIcon.png" width="24" align="left">Blackout + Hallowed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout + Hallowed <br> <img src="BlackoutIcon.png width="32" align="middle"> <img src="HallowedIcon.png width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="MajoraMoonIcon.png" width="24" align="left"><img src="EarthquakesIcon.png" width="24" align="left">Majora + Earthquakes</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Majora + Earthquakes <br> <img src="MajoraMoonIcon.png" width="32" align="middle"> <img src="EarthquakesIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="MeteorShowerIcon.png" width="24" align="left"><img src="EarthquakesIcon.png" width="24" align="left">Meteor Shower + Earthquakes</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Meteor Shower + Earthquakes <br> <img src="MeteorShowerIcon.png" width="32" align="middle"> <img src="EarthquakesIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="MeteorShowerIcon.png" width="24" align="left"><img src="ToxicSmogIcon.png" width="24" align="left">Toxic Meteors</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Toxic Meteors <br> <img src="MeteorShowerIcon.png" width="32" align="middle"> <img src="ToxicSmogIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

<details>
<summary><img src="MeteorShowerIcon.png" width="24" align="left">Mini Meteor Shower</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Mini Meteor Shower <br> <img src="MeteorShowerIcon.png" width="32" align="middle"> <br> |
| Mod:  | ??? |
| Danger Level:  | ??? |
| Scrap Value:  | ???  |
| Category:  | ??? |
| Primary weather of Category?  | ??? |
| Special Weather Type:  | N/A |
| Moon Filter:  | N/A |
| World Effects:  | ??? |
| Enemy Spawn Effects:  | N/A  |
| Scrap Spawn Effects:  | N/A |
| Interior Spawn Effects:  | N/A |
| Strategy:  | ??? |
| Images:  | ??? |

</details>

</details>

***