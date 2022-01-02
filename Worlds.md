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

### Pantheon
When your world starts, it will create a pantheon that is used for the rest of the generation. This allows characters and locations to be linked by what gods they follow. If toggled to export, the world will generate a single folder that will create a file for each god of each domain.