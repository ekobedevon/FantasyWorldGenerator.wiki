# World Generation
## Where is the the sauce?

So as I generated greater and greater land masses, I came to a realization. Simply, generating a world in this program is mostly pointless... ***mostly***. So here is why

### Randomness is not cheap

So with generation in this progress, it is just a lot of rand.choice(insert list), and that's fine, the issue is that that is not the cheapest system process, I have a 3700x and even my system stutters when exporting a continent. Now imagine you are not a pc enthusiast with a full rig and instead have a normal laptop, and you are exporting 3-5 **Continents**. Safe to it isn't super fast. A continent can have north of 11000 files when exported, so I would rather just give you the option to generate and export your own by clicking the buttons a couple more times.

### There is such thing as too much
Simply put, very few people need the detail of an entire world to run their game. While more details will be added to generation, it is important to understand that the tool is geared towards being a massive shallow ocean, instead of a deep pool. So for most people, I would be willing to bet a region is already more than enough detail. But alas, I give you the choice like mentioned above, to click and export to your intent.


## How do we address this?
### World File Title Generation
When ever you start the program, it will generate a world name. This is a unique title that will be to generate a your file name for your world. This allows you export multiple continents, regions, etc..  all to the same "World". This means you can generate all the exports and keep them in a single folder. In the future the program will allow you to set the file name and export to your already existing worlds. But one step at a times.


## General World Details
As the world generator gets more and more detail, one of the goals is to reduce the overall "randomness" and add connections between parts in the world. As that comes to fruition, that will be detail below. All of these "connection" details will be toggle export allowing you to decided if you want them as their own folders.
{"Agriculture": "Whurbin Graybeard, Diety of the Agriculture domain", "Air": "Dreali Iathrana, Diety of the Air domain", "Avarice": "Gell of Forgotten Snakes, Diety of the Avarice domain
### Pantheon
Upon starting the program, if their is not pantheon file in your settings, the program will create one for you to use in generation. This will be used for all generation for the program unless you choose to generate a new one. This also means by modifying the file, you can import your own custom pantheons for your world. Simply replace or create pantheon.json in settings with a file in the following format:
`
{
"Domain A":God of domain A,
 "Domain B":God of domain B
}
`
Adding lines for each god you have in your world.

This allows characters and locations to be linked by what gods they follow. If toggled to export, the world will generate a single folder that will create a file for each god of each domain.