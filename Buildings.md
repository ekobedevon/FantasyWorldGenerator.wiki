# Buildings
## Generation
When a Building is generated it is given 5 traits to define itself.

1. Building Type
2. Building Name
3. Owner
4. NPC Occupants
5. Hooks

### Building Types
While the system for generating races is similar to buildings, due to their complexity adding building_types requires modifying code. The build types provided from the start are as follows:
1. Normal Homes
2. Shops
3. Guilds
4. Government Buildings
5. Notable Housing
6. Craftsmen
7. Tavern
8. Religious

This should give you a wide enough berth to generate diverse worlds in a fantasy setting. To remove any of these from your worlds, simply remove the offending type from the "Building_Types.json" folder.

### Building Names
For the most part, the buildings generate with names randomly picked from a list of nouns, adjectives, and formats. There are some exceptions:
#### Taverns
Taverns have the option to be generated with a "Bar_Title", this means that on top of the generic name, it can have an added "Saloon" or "Tavern" to the end of its name to add some variety.
#### Religious Buildings
While these are also generated from a list, each temple will have a generic "domain" title for the god. This is to allow you to fill in with your own pantheon and to reduce scope in the short term. I do have plans to eventually generate pantheons and allow import of them, but for now this is the solution.
#### Government Buildings
As currently their is no city population metrics, all government builds are simple named as such. This allows you to decide what those buildings are on your own time. They still come with the needed information, but now all you have to do is decided what type of government building it is.
#### Housing/Notable Housing
These are generated with a simple suffix of who owns the house, allowing you to know who lives their before clicking on it.

### NPC Occupants
This list is all the NPCs who can be currently inside or around the building. Besides the Owner, the rest are generated independently of the building. This means you will sometimes very weird combinations of people nearby, allow this to fuel your storytelling, or just change them to fit your story.

### Hooks
Hooks are simple plot lines to guide your imagination, they have the basics to get your party intrigued and enough so you know where you are taking your party with a little pre-game prep.

After this section feel free to head onto the next, Cities.

