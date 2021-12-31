# NPC
## Generation
When a NPC is generated it is given 5 traits to define itself.

1. Name
2. Race
3. Sex
4. Age
5. Current Profession
6. Personality Traits/Origin

## Why these?
When designing this program, the goal is to minimize the trivial parts of world building, things that when randomly generated have very little effect on how the game is played allowing you to focus on what really matters. With this comes some decisions that needed to be made.

## Race Generation
How races are included in your world is talked more in depth in the [ADD LATER] section. To simplify it, when the program starts, it checks that each race folder is setup correctly, if so it adds it as as valid option. When generating it simply will pick one from all of them and attach that to the NPC.

## Profession
Professions are generated in 2 ways depending on how the NPC is generated. The first being if the NPC is generated alone, the second being as part of a larger structure.
#### Alone
If the NPC is generated alone, its profession is picked from a master list of all professions available.

## Personal Details/Origin
In order to help guide your role playing, origins are include in order to help you plan the backstory and actions of the NPC.


#### Part of larger structure
When a building or larger organization is generated, it will always generate a "Owner" of said organization. This person is supposed to represent either the literal owner of said group/building, or just the most influential person in the organization. Because of this when those larger classes are generated, they automatically update the tile of their "Owner" to reflect such. This give titles such as "Leader of X" or "Owner and Operator of Y".


## Why include sex?
This has both an answer and a solution that will be implemented in the future. The reason that "Sex" was included as part of the generation is simply that most name list have both female and male columns. As a non binary person myself I can understand wanting the option to have character represent yourself in the game world. My solution to this comes in the design for the name generation. The frame work has already been set as seen here.

![Example of future non binary implementation](https://i.imgur.com/tHmuSdo.png)

And once generator has the base scale I strive for, that will be one of the first things I go back to and add in. But for now, as this is a solo project, I must minimize scope when ever possible.
 

After reading this feel free to head to the next portion, [Buildings](https://github.com/ekobedevon/FantasyWorldGenerator/wiki/Buildings)!

