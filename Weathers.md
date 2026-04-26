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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">None</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | None <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/e6583e3b-c9d4-41d9-bca5-978f94e6122e" width="24" align="left">Foggy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | None <br> <img src="https://github.com/user-attachments/assets/e6583e3b-c9d4-41d9-bca5-978f94e6122e" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/9f2e0c6b-2fa5-454d-907b-e6effc9a53a5" width="24" align="left">Cloudy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | None <br> <img src="https://github.com/user-attachments/assets/9f2e0c6b-2fa5-454d-907b-e6effc9a53a5" width="32" align="middle"> <br> |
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
<summary>(Special Weathers)</summary>
<details>
<summary><img src="https://github.com/user-attachments/assets/e6583e3b-c9d4-41d9-bca5-978f94e6122e" width="24" align="left">Light Fog</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | None <br> <img src="https://github.com/user-attachments/assets/e6583e3b-c9d4-41d9-bca5-978f94e6122e" width="32" align="middle"> <br> |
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
</details>

***

# Wet Weathers

<details>
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Rainy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Rainy <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Flooded <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Stormy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Hurricane</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Hurricane <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Tornado</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Tornado <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Eclipsed + Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Flooded <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Eclipsed + Rainy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Rainy <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Foggy + Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Flooded <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Foggy + Rainy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Rainy <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Stormy + Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Flooded <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Stormy + Rainy</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Rainy <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Stormy + Rainy + Eclipsed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Rainy + Eclipsed <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Stormy + Rainy + Flooded</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Rainy + Flooded <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Stormy + Rainy + Flooded + Eclipsed</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Rainy + Flooded + Eclipsed <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Rainy + Blackout</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Rainy + Blackout <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Stormy + Solar Flare</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Stormy + Solar Flare <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Risk of Rain</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Risk of Rain <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Risk of Rain 2</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Risk of Rain 2 <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Flash Flood</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Flash Flood <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Dust Clouds</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Dust Clouds <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Heatwave</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Hewatwave <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Heatwave + Majora</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Heatwave + Majora <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Snowfall <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Blizzard</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blizzard <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Blackout + Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blackout + Snowfall <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Eclipsed + Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Eclipsed + Snowfall <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Aurora Borealis</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Aurora Borealis <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Foggy + Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Foggy + Snowfall <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Blizzard > Snowfall</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Blizzard > Snowfall <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Snowfall > Blizzard</summary>

<br/><br/>

| Weather Info  | Value | 
| ------------- | ------------- |
| Name:  | Snowfall > Blizzard <br> <img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="32" align="middle"> <br> |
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
<summary>(Special Weathers)</summary>
</details>

***




# Mild Weathers
These weathers are pretty chill, good for new players or when trying to avoid a wipe, but not very profitable.
<details>

<summary><img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="24" align="left">Clear</summary>

<img src="https://github.com/user-attachments/assets/3741c5d7-cb9b-4725-8872-07edb72770d1" width="48" align="left">
<br/><br/>

* Mod: Vanilla
* Scrap Value: Default
* Most likely preceding weather: Windy (25% to Clear)
* Most likely following weather: Cloudy (22% to Cloudy) / Dust Clouds (22% to Dust Clouds)
* Weather conditions: Precedes any weather, especially deadly ones
* Moon filter: Not on StarlancerZero
* Effects: None
* Strategy: None
* Forecast Strategy: Since it is chill and leads into other chill weathers, it is a very stable option for the start of a quota if you want it to remain chill, but undesirable if you want more profitable weather
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=1633003837&format=image" width="480">

</details>
<details>

<summary><img src="https://github.com/user-attachments/assets/9f2e0c6b-2fa5-454d-907b-e6effc9a53a5" width="24" align="left">Cloudy (Modded)</summary>

<img src="https://github.com/user-attachments/assets/9f2e0c6b-2fa5-454d-907b-e6effc9a53a5" width="64" align="left">
<br/><br/>

* Mod: MrovWeathers
* Scrap Value: -50% Scrap Count, +75% Scrap Value
* Most likely preceding weather: Foggy (29% to Cloudy)
* Most likely following weather: Rainy (44% to Rainy)
* Weather conditions: Can precede any weather, but mostly only occurs after Foggy and Clear.
* Moon filter: Not on Synthesis, Asteroid-13, Atlas Abyss, Triskelion or Black Mesa
* Effects: *Slightly* darker outside
* Strategy: The weather itself doesn't really do anything, but the way it affects scrap is quite important. On its own, going purely off of scrap values, it is a net negative compared to clear. However, since some loot is affected by the +75% value multiplier but not affected by the -50% scrap amount (you can't have HALF an apparatus after-all), the value is actually a lot more than clear assuming there is apparatus, beehives, crates etc. to loot. This also works with scraps from Rusty Dice, so it is recommended to roll them on Cloudy days. This weather should be avoided on moons with no Crates and Interiors that don't have an Apparatus
* Forecast Strategy: The chance for Rainy or Snowfall following is very high, meaning it will likely lead into slightly more profitable weather, but will take another 2 cycles or so until it gets to very profitable weather.
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=428639721&format=image" width="480">

</details>

</details>

# Wet Weathers
These weathers tend to follow after Cloudy as well as each other, with a variety of effects and scrap values.

<details>

<summary><img src="https://github.com/user-attachments/assets/b38de1dd-dbef-424b-9909-574ff32f0c74" width="16" align="left">Rainy</summary>

<img src="https://github.com/user-attachments/assets/b38de1dd-dbef-424b-9909-574ff32f0c74" width="64" align="left">
<br/><br/>
<br/><br/>

* Mod: Vanilla
* Scrap Value: +10%
* Most likely preceding weather: Cloudy (44% to Rainy)
* Most likely following weather: Flooded (19% to Flooded)
* Weather conditions: Mostly occurs after Cloudy, but can occur from any weather. Cannot occur after Meteor Shower.
* Moon filter: On most moons that have normal terrain
* Effects: Random puddles of quicksand (usually brown mud) outside. They slow and eventually drown players, enemies are unaffected. Snailcats get a 1.5x spawn rate.
* Strategy: Check the floor and make a mental note of quicksand spots for later. Avoid going off cliffs blindly or taking risky jumps, Horseshoot crabs etc.
* Forecast Strategy: Very commonly leads into more intense wet weathers like Stormy and Flooded, which are also more profitable so it could be worth landing on early for those, or avoided to dodge those weathers
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=877919753&format=image" width="480">

</details>

<details>
<summary><img src="https://github.com/user-attachments/assets/e6583e3b-c9d4-41d9-bca5-978f94e6122e" width="20" align="left">Foggy</summary>

<img src="https://github.com/user-attachments/assets/e6583e3b-c9d4-41d9-bca5-978f94e6122e" width="80" align="left">
<br/><br/>
<br/><br/>

* Mod: Vanilla
* Scrap Value: +25%
* Most likely preceding weather: Flooded (22% to Foggy) / Rainy (19% to Foggy)
* Most likely following weather: Cloudy (29% to Cloudy)
* Weather conditions: Occurs after most Wet weathers. Cannot occur after Heatwave
* Moon filter: On most moons
* Effects: Fog covers the landscape, impairing vision of players and slightly that of enemies. Mistress has a 3x spawn rate during Foggy, and Rabbit Magicians/Manor Lords get a 2x spawn rate.
* Strategy: Fog should be avoided as much as possible on moons that players are unfamiliar with the layout of unless they have a map open or else it is very easy to get lost, wasting time and increasing the chance of falling into danger or into enemies
Fog multiplies the danger from outside enemies, bees, quicksand etc. as you have less time to react to them. Fog does not fully impair the vision of enemies like giants, making it more in the enemies' favour. Fog is less impactful on smaller moons due to less distance needed to travel in the fog. a Foghorn item can be bought from the store on Oxyde, which clears all the fog as well.
* Forecast Strategy: It can lead into more deadly/profitable weathers, but generally leads back into more calm weathers like Cloudy and Rainy, making Foggy generally a safe bet but not likely to lead into anything profitable.
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=1858271516&format=image" width="480">

</details>

<details>
<summary><img src="https://github.com/user-attachments/assets/293b2ac9-5ff5-4b2f-8f25-c23e16019b03" width="20" align="left">Flooded</summary>

<img src="https://github.com/user-attachments/assets/293b2ac9-5ff5-4b2f-8f25-c23e16019b03" width="80" align="left">
<br/><br/>
<br/><br/>

* Mod: Vanilla
* Scrap Value: +35%
* Most likely preceding weather: Rainy (19% to Flooded)
* Most likely following weather: Foggy (22% to Foggy) / Stormy (17% to Stormy)
* Weather conditions: Occurs after most Wet weathers. Cannot occur after Warm weathers
* Moon filter: Understood to be on most moons, but usually isn't implemented on most modded moons or ones with very weird terrain
* Effects: Water will rise up from a set starting height to a set ending height by the end of the day, varying between moons. On some moons, this will be inverted, and the water will start high and go DOWN to a set height (Inverse Flooded). Water slows down players and eventually drowns them if they are submerged for too long. Players cannot swim. Splashing around in the water generates noise. Enemies are completely unaffected. Snailcats get a 1.5x spawn rate.
* Strategy: Flooded is generally a very impactful weather since it slows down players and makes them much more vulnerable to enemies outside, incentivising looting as quickly as possible. Some fire exits or routes may even begin already submerged depending on the moon. In the case of reverse flooding, this changes so that waiting until the water goes down makes life easier, at the cost of giving more time for enemies to spawn and less time to loot indoors.
Obviously routes on high ground should be kept clear and utilised as much as possible. Bees and other loot outside should be collected before they get submerged. Thanks to the Oxygen system, players can push through underwater sections for a period of time, so long as they keep an eye on the Oxygen. OxyBoost canisters bought from the store can be used to prolong the Oxygen meter to stay underwater for longer.
* Forecast Strategy: Has a decent chance to lead into Stormy / Foggy which are fairly profitable, but not much chance to lead into any other profitable weathers
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=630212622&format=image" width="480">

</details>

<details>
<summary><img src="https://github.com/user-attachments/assets/c00cf03b-1296-44b4-b0a6-58150a56ea1d" width="16" align="left">Stormy</summary>

<img src="https://github.com/user-attachments/assets/c00cf03b-1296-44b4-b0a6-58150a56ea1d" width="64" align="left">
<br/><br/>
<br/><br/>

* Mod: Vanilla
* Scrap Value: +30%
* Most likely preceding weather: Heatwave (23% to Stormy) / Flooded (17% to Stormy)
* Most likely following weather: Rainy (12% to Rainy) / Stormy (12% to Stormy) / Foggy (12% to Foggy) / Flooded (12% to Flooded) / Cloudy (12% to Cloudy)
* Weather conditions: Mostly occurs after Wet weathers, but uniquely occurs after Warm weathers too. Cannot occur after Meteor Shower.
* Moon filter: On most moons
* Effects: Lightning periodically strikes conductive scraps and equipment outside, killing players or enemies caught in the way. Lightning striking the ship will toggle the lights and monitor screen off. Snailcats get a 1.5x spawn rate.
* Strategy: Players must listen and watch carefully for items that begin sparking in the inventory or on the ground. When this happens, they should be dropped and backed away from until the lightning strikes. The lighting can sometimes immediately charge and strike the same thing again, so pay close attention. Avoid dumping metal items in dumb spots like directly in front of entrances or the ship to avoid unexpected deaths. When using a cruiser, be careful as lighting will strike the roof where the item was a split second ago.
Since the lightning literally comes down to try to hit its target, it can be blocked via ceiling, or sometimes if the player hugs a tree or other tall object, causing it to hit the top of that instead. Lightning randomly strikes around the map, dealing half the damage it does normally. Not much can be done about this. Lightning can also be used to kill enemies. Bait them over conductive things about to be struck to kill them. This is especially useful against Sapsuckers, as they move very predictably and once killed, all their eggs are free to steal. Stormy is less impactful on smaller moons due to less distance needed to travel with conductive items.
* Forecast Strategy: Profitable and leads into other profitable wet weathers often, making it slightly risky but worth it if you are confident
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=329556044&format=image" width="480">

</details>

<details>
<summary><img src="https://github.com/user-attachments/assets/c938e675-4575-4149-9902-e014c4eb2478" width="16" align="left">Tornado</summary>

<img src="https://github.com/user-attachments/assets/c938e675-4575-4149-9902-e014c4eb2478" width="64" align="left">
<br/><br/>
<br/><br/>

* Mod: CodeRebirth
* Scrap Value: +40%
* Most likely preceding weather: Stormy (9% to Tornado) / Dust Clouds (8% to Tornado)
* Most likely following weather: Clear (25% to Clear)
* Weather conditions: Rare at all times, only becoming slightly more common following Stormy or Dust Clouds
* Moon filter: On all moons except Asteroid-13, Triskelion and Black Mesa
* Effects: A tornado spawns outside at the start of the day after a small delay, dragging in players over a considerable distance. Once inside of it, players are spun around and smacked into terrain, and eventually thrown out at a random angle. Enemies are unaffected. The tornado moves around the map randomly. -3 Outdoor and Daytime power, +6 indoor power. Redwood Giants will not spawn during Tornados.
* Strategy: Players should keep as much distance from the Tornado as possible, and avoid using exits that are near it and wait for it to move. Players caught can be teleported out to be saved. Players being dragged in should drop all items immediately to A) reduce their weight to give them a better chance of escaping and B) ensure the items are safe, as if the player is thrown out of bounds with them then they cannot be retrieved. Tornado also increases the amount of inside spawns and lowers the daytime and outside spawns, naturally making any moon more challenging even if the Tornado can be avoided as well as decreasing the chance for beehives, but with the slight benefit of there being less outside enemies later to deal with.
* Forecast Strategy: Very dangerous and profitable, but generally is followed by very chill weathers such as Clear and Dust Clouds. Could be a good idea for lots of profit early in a quota and then a smoother time for the remaining days there, but might actually be less profitable that landing on a less profitable day 1 that leads into other weathers
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=227383953&format=image" width="480">

</details>

# Warm Weathers

<details>
<summary><img src="https://github.com/user-attachments/assets/ab13fa86-ca89-435d-a3c2-35f1487e7a19" width="24" align="left">Dust Clouds</summary>

<img src="https://github.com/user-attachments/assets/ab13fa86-ca89-435d-a3c2-35f1487e7a19" width="48" align="left">
<br/><br/>

* Mod: Dusted (Technically Vanilla but unused)
* Scrap Value: +10%
* Most likely preceding weather: Clear (22% to Dust Clouds) / Meteor Shower (21% to Dust Clouds)
* Most likely following weather: Heatwave (17% to Heatwave) / Dust Clouds (17% to Dust Clouds again) / Clear (17% to Clear)
* Weather conditions: Cannot occur after Wet / Cold Weathers except Windy. Has a fairly high chance to occur after most other weathers. 
* Moon filter: Cannot occur on Snowy Moons.
* Effects: A minor beige fog over the landscape that fluctuates in intensity, which can be very hard to notice on some moons, similar to the one seen on Experimentation. Enemies are not affected by it. It also massively increases the spawn rate of Monarchs, allowing them to spawn on their own.
* Strategy: The weather is a less impactful version of Foggy. The fog "rolls" in and out overtime, meaning you can see things further away if you wait slightly. The boosted Monarch spawn rate also makes them more of a threat on deset moons, as they chase players easily and have a powerful laser attack, yet killing them can net plenty of rewards.
* Forecast Strategy: Most Wet / Cold Weathers do not occur after this one. Its a safe bet it will either transition to another Dust Clouds / Heatwave, or into Stormy / Tornado / Foggy, all of which are fairly profitable, so it could be worth landing on first day for those better weathers later.
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=1837214708&format=image" width="480">

</details>

<details>
<summary><img src="https://github.com/user-attachments/assets/bf66913b-6d9a-4933-90cd-c6e22c9a6f2f" width="24" align="left">Heatwave</summary>

<img src="https://github.com/user-attachments/assets/bf66913b-6d9a-4933-90cd-c6e22c9a6f2f" width="104" align="left">
<br/><br/>
<br/><br/>

* Mod: LethalElements
* Scrap Value: +15%
* Most likely preceding weather: Dust Clouds (17% to Heatwave) / Heatwave (15% to Heatwave again)
* Most likely following weather: Stormy (23% to Stormy)
* Weather conditions: Low chance to occur from non Cold/Wet weathers. Cannot occur after Cold/Wet weathers. Higher chance to occur after Dust Clouds or another Heatwave.
* Moon filter: Cannot occur on Snowy moons or Gloom.
* Effects: Players outside slowly build up a heatstroke effect, which slows movement, increases stamina loss and decreases stamina gain, and distorts vision slightly. Enemies unaffected. The effect wears off when inside the ship or interior. Cactus Giants have a 2x spawn rate during Heatwaves, and Monarchs have a low chance to spawn naturally.
* Strategy: Whilst simple, this effect punishes players outside, making traversing more of a pain on larger moons. Fighting or even trying to run away from enemies outside is more tricky. Players who are unfamiliar with the moon and get lost get punished harder. Because of this, moons people are unfamiliar with as well as large moons in general should be avoided. Smaller moons are less impactful due to less distance needed to travel under the effects of Heatwave.
* Forecast Strategy: Since it leads into Stormy often, or into more Heatwave, or into Dust Clouds which leads into Heatwave etc. this weather pipelines into Stormy very often, which is profitable and has good chances for other profitable Wet weathers, so Heatwave can be good to land on early. The odds on it becoming clear is slim though, so it may not be a good idea if you want to avoid deadlier weather.
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=1232875925&format=image" width="480">

</details>

# Cold Weathers
These weathers tend to follow Cloudy like the wet weathers, however they have a habit of "looping" in on themselves much more, sometimes creating a "perpetual winter" on whatever moon they start looping on until the cycle is eventually broken by rain or some other wet weather.

<details>
<summary><img src="https://github.com/user-attachments/assets/e4ebd897-80a2-4c1c-9faa-9e6fb5e1ee96" width="24" align="left">Snowfall</summary>

<img src="https://github.com/user-attachments/assets/e4ebd897-80a2-4c1c-9faa-9e6fb5e1ee96" width="80" align="left">
<br/><br/>
<br/><br/>

* Mod: LethalElementsBeta
* Scrap Value: +30%
* Most likely preceding weather: Blizzard (29% to Snowfall) / Snowfall (22% to Snowfall again) / Cloudy (22% to Snowfall)
* Most likely following weather: Blizzard (22% to Blizzard) / Snowfall (22% to Snowfall again) / Cloudy (22% to Cloudy)
* Weather conditions: Very low chance to occur after some weathers, but mostly only occurs after Cloudy, another Snowfall, or a Blizzard. Cannot occur after a Warm weather, Toxic Smog, or any Wet weathers besides Rainy and Foggy.
* Moon filter: Cannot occur on Desert moons, Embrion, Asteroid13, Derelict, Triskelion, Halation, Maritopia, Auralis (Bug), Gloom, Atlas Abyss, or Secret Labs. It is mostly only seen on Forested / Snowy Moons.
* Effects: Snow falls onto the landscape, gradually building up. Snow slows players and reduces visibility but does not effect enemies at all. Water is also frozen, meaning players can walk over it. Snow can be cleared somewhat through repeatedly walking through, using a shovel or using a cruiser. Mistress, Manor Lords and Rabbit Magicians have a 2x spawn rate during Snowfall.
* Strategy: Functionally the weather is effectively less severe flooded. The same principles apply: You want to loot quickly before it builds up, and its more impactful on larger moons. Unlike flooded however, entire entrances don't begin submerged on some moons, and the frozen water can sometimes be useful for avoiding otherwise fatal slips. Shovelling or Cruising a route from ship to entrance(s) can make traversal much easier outside. A mental note should be made of any hazards or loot on the floor before the snow covers them up, and in general Beartraps are hard to avoid in this weather.
* Forecast Strategy: Snowfall frequently leads into itself, Blizzard and Cloudy. Because of this, it can reliably be quite profitable and worth going to as long as you are comfortable with the cold weathers. Cloudy will lead into Rainy which is less profitable than Snowfall and Blizzard, but still better than nothing, and generally not too dangerous.
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=1432487623&format=image" width="480">

</details>

<details>
<summary><img src="https://github.com/user-attachments/assets/5f3b0479-4317-4fd6-b1cb-e7e9d77242d2" width="24" align="left">Blizzard</summary>

<img src="https://github.com/user-attachments/assets/5f3b0479-4317-4fd6-b1cb-e7e9d77242d2" width="90" align="left">
<br/><br/>
<br/><br/>

* Mod: LethalElementsBeta
* Scrap Value: +45%
* Most likely preceding weather: Blizzard (29% to Blizzard again) / Snowfall (22% to Blizzard)
* Most likely following weather: Blizzard (29% to Blizzard Again) / Snowfall (29% to Snowfall)
* Weather conditions: Very low chance to occur after some weathers, but mostly only occurs after a Snowfall or another Blizzard. Cannot occur after a Warm weather, Toxic Smog or Flooded.
* Moon filter: Cannot occur on Desert moons, Embrion, Asteroid13, Derelict, Triskelion, Halation, Maritopia, Auralis (Bug), Gloom, Atlas Abyss, or Secret Labs. It is mostly only seen on Forested / Snowy Moons.
* Effects: Similar to Snowfall, except the snow already starts built up, players are pushed around outside, visibility is reduced, and players can periodically take damage outside if caught during a strong gust. Mistress, Manor Lords and Rabbit Magicians have a 2x spawn rate during Blizzard.
* Strategy: The same strategy applies as in Snowfall, except players should now also minimise how much they are outside to avoid the random damage applied by the weather. The pushing effect should also be observed when near cliffs or parkour to avoid deaths.
* Forecast Strategy: Blizzards frequently leads into itself and Snowfall. Because of this, it can reliably be quite profitable and worth going to as long as you are comfortable with the cold weathers. If you want to avoid Snowy weathers or Wet weathers, this should be avoided.
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=794108547&format=image" width="480">

</details>

# Special Event Weathers
These weathers generally have a low flat chance to occur at all times, and "break" the current weather cycle as the following weather after these ones tend to be clear or otherwise "normal" again. These weathers also tend to be some of the deadliest but most profitable weathers too!

<details>
<summary><img src="https://github.com/user-attachments/assets/afc1512b-e899-44ed-b5f2-078c8070a834" width="24" align="left">Eclipsed</summary>

<img src="https://github.com/user-attachments/assets/afc1512b-e899-44ed-b5f2-078c8070a834" width="48" align="left">
<br/><br/>

* Mod: Vanilla
* Scrap Value: +40%
* Most likely preceding weather: Eclipsed (5% to Eclipsed Again), Foggy (3% to Eclipsed)
* Most likely following weather: Clear (18% to Clear) / Rainy (18% to Rainy) / Dust Clouds (18% to Dust Clouds)
* Weather conditions: Very low chance following all weathers. Slightly higher chance following another Eclipse.
* Moon filter: On all moons.
* Effects: Inside and outside spawns are increased, causing outside enemies to spawn much earlier in the day (sometimes immediately), and more enemies are present indoors. Mistress, Manor Lords and Rabbit Magicians has a 2x spawn rate during Eclipsed, and Monarchs have a low chance to spawn naturally.
* Strategy: Players should treat being outside at the start of the day like how they would when outside at night on normal weather (lookout for enemies, be careful making noise etc.)
Players should also expect to find enemies immediately upon entering.
Other than that, the strategy doesn't change much, but it does make trips much harder. Collecting Beehives and other outside loot, or even items from the dropship, is much riskier than usual. Eclipsed is less impactful on moons lacking dangerous outside enemies / enemies players are comfortable handling, as thats the main effect from the weather mitigated.
* Forecast Strategy: The following weather here is usually "reset", meaning it tends to go back to Clear / Rainy / DustClouds / Cloudy. This means that whilst Eclipsed itself is profitable, the following days are unlikely to be but will also be much safer. This works two-fold. This means you can land here and attempt to get as much profit early on, and then play it safer on the last 1 or 2 days, or if you have credits you can route around to find more profitable weather. If the first day goes poorly due to the dangerous weather and you don't have enough to route elsewhere, the following weather is likely to be calm so you still have an opportunity to make a comeback. However, the chance for the next weather to be Eclipsed or Meteor Shower is double that of normal, still only combined at around 11% though.
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=530985489&format=image" width="480">

</details>

<details> 
<summary><img src="https://github.com/user-attachments/assets/d0496e00-ce3e-49a2-89ea-513ccb2c1f9f" width="16" align="left">Solar Flare</summary>

<img src="https://github.com/user-attachments/assets/d0496e00-ce3e-49a2-89ea-513ccb2c1f9f" width="64" align="left">
<br/><br/>
<br/><br/>

* Mod: LethalElements
* Scrap Value: +25%
* Most likely preceding weather: Meteor Shower (16% to Solar Flare)
* Most likely following weather: Blackout (22% to Blackout)
* Weather conditions: Low chance following all weathers. Cannot occur after Eclipsed, and a higher chance to occur after a Meteor Shower.
* Moon filter: On all moons. Has a flat chance to always spawn on Derelict and StarlancerZero, including on the first day.
* Effects: Electronics malfunction. Batteries drain faster outside, security doors toggle open/shut randomly, turrets randomly go berserk, lights flicker in the facility, the ship monitor screen is distorted, and walkie audio is garbled. Teleporters may also malfunction, and Old Birds may awake or shut off at random. An Aurora effect can be seen in the sky. The severity of the solar flare is random and announced at the start of the day. Jimothys, Nancys, Peacekeepers, Guardsmen, and Scrap-E will not spawn during a Solar Flare, and Mistress/Manor Lords/Rabbit Magicians have a 2x spawn rate during a Solar Flare.
* Strategy: The weather effectively means no speaking through walkies or seeing people on the monitor screen. Walkies however can still be typed through. Battery items should avoid being turned on outside to conserve power. Rarely, security doors may shut with unfortunate timing and trap players. Other than that, Solar Flare has little to no effect on players not using any gear at all. 
Solar Flare is less impactful on smaller moons due to less distance needed to travel outside with the effect active.
* Forecast Strategy: The following weather here is usually "reset", meaning it tends to go back to Clear / Rainy / DustClouds / Cloudy. This means that whilst Solar Flare itself is fairly profitable, the following days are unlikely to be but will also be much safer. However, the 22% chance for a Blackout is a big potential for even more danger and profit. Because of this, this weather isn't quite as profitable as others in this category, but it can at least lead into another one.
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=1182894472&format=image" width="480">

</details>

<details>
<summary><img src="https://github.com/user-attachments/assets/f5a16f2d-cd7b-48f4-aea0-79792a5c52b3" width="32" align="left">Blackout</summary>
<img src="https://github.com/user-attachments/assets/f5a16f2d-cd7b-48f4-aea0-79792a5c52b3" width="64" align="left">
<br/><br/>

* Mod: MrovWeathers
* Scrap Value: +35%
* Most likely preceding weather: Solar Flare (22% to Blackout)
* Most likely following weather: Clear (19% to Clear) / Rainy (19% to Rainy) / Dust Clouds (19% to Dust Clouds)
* Weather conditions: Low chance following all weathers. Slightly higher chance following a Snowfall/Blizzard, much higher chance following a Solar Flare, and can never occur back to back with another Blackout.
* Moon filter: None
* Effects: Almost all lights are off outside the ship including inside, and the environment is naturally much darker than normal, to the point of being impossible to navigate without a flashlight (or turning up gamma if you're a pussy). Mistress, Rabbit Magicians and Manor Lords have a 2x spawn rate during a Blackout.
* Strategy: Like Foggy, knowledge of the outside layout of the moon is extremely important to minimise getting lost, but even then a flashlight is strongly recommended. The reliance on them makes this weather almost a 100% avoidance unless you have flashlights. Since its dark inside too, battery should be conserved as much as possible, as running out can often always cause a player to get lost. Radar boosters are a endless source of light around you as well as lanterns (from crates or Seichi), making them surprisingly useful.
* Forecast Strategy: The following weather here is usually "reset", meaning it tends to go back to Clear / Rainy / DustClouds / Cloudy. This means that whilst Blackout itself is very profitable, the following days are unlikely to be but will also be much safer. This is further exemplified by Blackout being unable to spawn on the same moon twice in a row, almost guaranteeing a calm weather. This works two-fold. This means you can land here and attempt to get as much profit early on, and then play it safer on the last 1 or 2 days, or if you have credits you can route around to find more profitable weather. If the first day goes poorly due to the dangerous weather and you don't have enough to route elsewhere, the following weather is likely to be calm so you still have an opportunity to make a comeback.
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=488167698&format=image" width="480">

</details>

<details>
<summary><img src="https://github.com/user-attachments/assets/cc790b6a-149d-4ae7-ae7c-85087f810278" width="16" align="left">Meteor Shower</summary>
<img src="https://github.com/user-attachments/assets/cc790b6a-149d-4ae7-ae7c-85087f810278" width="64" align="left">
<br/><br/>
<br/><br/>

* Mod: CodeRebirth
* Scrap Value: +50%
* Most likely preceding weather: Eclipsed (5% to Meteor Shower)
* Most likely following weather: Toxic Smog (21% to Toxic Smog) / Dust Clouds (21% to Dust Clouds) / Solar Flare (16% to Solar Flare)
* Weather conditions: Low chance following all weather
* Moon filter: On all moons except Black Mesa
* Effects: Meteors rain down over the course of the day, insta-killing players hit by them directly as well as doing AoE damage, and leaving behind fire which damages players overtime in it. The explosions affect enemies, but not the fire. Meteors can strike entrances or directly into the ship. Gems are sometimes spawned by the meteors. After around 5:30pm, the meteors stop raining down. -3 Outdoor and Daytime power, +6 indoor power. Redwood Giants will not spawn during Meteor Showers.
* Strategy: Meteor showers encourage players to dash towards entrances or inverse in as soon as possible to minimize the chance of being struck. Since meteors stop after 6pm, the general strategy is to wait inside until the meteors stop, and then come outside late to bring items back safely and collect gems. As its unsafe to stay in the ship during a meteor shower, this makes having a ship guy or recharging equipment more challenging. This also means players stay indoors more, where the power level is also increased, increasing the chance of encounters with dangerous enemies. Outside, Meteors can be dodged if you look directly up at them and watch their trajectory to predict where they will land. Searching for Beehives or other outside loot is strongly advised against until later in the day, and even then the chance for bees is decreased due to the power level changes.
Meteor Showers are more impactful on smaller moons due to a smaller area where the same amount of meteors will strike, compared to large moons where they spread out. However this also means its easier to gems spawned from the Meteors.
* Forecast Strategy: Unlike most special event weather which "resets" to calm weather, Meteor Showers are almost always followed by Toxic Smog, Solar flares or Dust Clouds, but also have a boosted chance to then be Heatwave, Flooded or Foggy too. All of these are profitable weathers (With Dust Clouds commonly leading into Heatwave and then Stormy anyways), means that Meteor Shower uniquely tends to lead into more profit but also more deadly weather. Therefore, it can be a very strong day-1 choice for getting lots of scrap and then continuing to do so, but should also be avoided if players want an easier time. 
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=810178329&format=image" width="480">

</details>

<details>
<summary><img src="https://github.com/user-attachments/assets/6ebeb17b-40ba-414f-bfcf-9ad915920458" width="24" align="left">Toxic Smog</summary>

<img src="https://github.com/user-attachments/assets/6ebeb17b-40ba-414f-bfcf-9ad915920458" width="90" align="left">
<br/><br/>
<br/><br/>

* Mod: LethalElementsBeta
* Scrap Value: +35%
* Most likely preceding weather: Meteor Shower (21% to Toxic Smog)
* Most likely following weather: Clear (18% to Clear) / Rainy (18% to Rainy) / DustClouds (18% to DustClouds)
* Weather conditions: Very low chance following most weathers. Much higher chance to occur after a Meteor Shower or another Toxic Smog. Cannot occur after Windy, Snowfall or Blizzard. 
* Moon filter: On all moons except Derelict, Solace and Seichi
* Effects: Very similar to Foggy, except its green and there is pockets of a thicker, darker gas that damages players overtime and visually gives them the TZP effect. These gas pockets spawn indoors as well as outdoors. Enemies are unaffected (???)
* Strategy: The outside strategy remains the same as Foggy, except you should now avoid the gas pockets too. Inside however is worse, as the gas pockets make staying near them dangerous, which can cause problems on small claustrophobic interiors, when dealing with enemies, or when avoiding other traps. On larger interiors and moons, the weather is less impactful due to the gas being spread out, yet the fog is easier to deal with on smaller moons due to less distance needing to be covered.
* Forecast Strategy: The following weather here is usually "reset", meaning it tends to go back to Clear / Rainy / DustClouds / Cloudy. This means that whilst Toxic Smog itself is very fairly profitable, the following days are unlikely to be but will also be much safer. However, the chance for another Toxic Smog is increased (now 9%), so its possible it could loop on itself slightly. Generally though, the following weather will be safer.
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQR808gwqDk5gbau1ZmOx6maBVYLugoL9RvScRvy49C_ffhwKGAfKNz-e0SgBAGFbtlsqIbrcTg1jfY/pubchart?oid=878273517&format=image" width="480">

</details>

<details>
<summary><img src="https://github.com/user-attachments/assets/f5a16f2d-cd7b-48f4-aea0-79792a5c52b3" width="32" align="left">Night Shift</summary>
<img src="https://github.com/user-attachments/assets/f5a16f2d-cd7b-48f4-aea0-79792a5c52b3" width="64" align="left">
<br/><br/>

* Mod: CodeRebirth
* Scrap Value: N/A
* Most likely preceding weather: N/A
* Most likely following weather: N/A
* Weather conditions: Only appears on Oxyde, 100% of the time, as long as it isn't the last day
* Moon filter: Only appears on Oxyde
* Effects: Makes the entire moon dark like with Blackout, and causes outside enemies to spawn immediately and constantly
* Strategy: Since it only occurs on Oxyde, all strategy is specific to the moon itself. All Night Shift does is makes navigating harder, and causes enemies to spawn much more. It exists as a deterrent to players to avoid visiting Oxyde outside of selling day. If you do still plan to visit when Night Shift is active, then you can still sell or visit the shop / upgrade station, just be fast and avoid the enemies as best as you can.
* Forecast Strategy: N/A

</details>

# Combined Weathers
Combined Weathers are when 2 or more weathers are present at the same time. Combined weathers follow these behaviours:
* They occur at a very low chance following any normal weather
* They do not occur back-to-back. A combined weather cannot follow another combined weather
* They follow the same rules as normal weathers do following each other. For example, Snowfall has a 0 chance to occur after Heatwave, so any combined weather that includes Snowfall will not occur after a Heatwave too
* Similarly, the weathers following a Combined Weather are a mix of the weathers that follow each individual weather a part of it. E.g. since the chance for a Blackout to occur has a higher weight following Snowfall as well as Solar Flare, that means Snowfall + Solar Flare will also have a high chance to be followed by a Blackout
* The scrap value of combined weathers, like normal weathers, are based on their danger levels, not just a simple addition each individual weather scrap value

There are too many combined weathers to detail the strategy, counterplay and odds of all of them occurring, but the general strategy can be understood as to treat them as high-value high-risk weather, and the counterplay is usually just a blend of the counterplay of each individual weather. Here is their names and scrap values:
* Blackout + Snowfall = +45%
* Blackout + Solar Flare = +70%
* Eclipsed + Blackout = +70%
* Eclipsed + Flooded = +60%
* Eclipsed + Rainy = +42.5%
* Eclipsed + Snowfall = +55%
* Eclipsed Flare (Eclipsed + Solar Flare) = +50%
* Foggy + Blackout = +70%
* Foggy + Eclipsed = +50%
* Foggy + Flooded = +40%
* Foggy + Rainy = +30%
* Foggy + Snowfall = +40%
* Foggy + Solar Flare = +35%
* Rainy + Blackout = +40%
* Snowfall + Solar Flare = +35%
* Stormy + Flooded = +40%
* Stormy + Rainy = +35%
* Stormy + Rainy + Eclipsed = 50%
* Stormy + Rainy + Flooded = +60%
* Stormy + Rainy + Flooded + Eclipsed = +100%
* Stormy + Solar Flare = +35%