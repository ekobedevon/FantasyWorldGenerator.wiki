#Customization
While the tool finishes its initial development, certain parts are for sure finished and can be modified with little to no worry about it causing issues with your generator. Below are the currently supported ways to modify your generator and it will be updated as time goes on.

## World Races
Currently how the race generation works in the generator is by reading the files in your "Races" Folder like the image attached below:
![Race folder with valid examples](https://i.imgur.com/GQTES02.png)

When initializing, the generator checks each folder if it is valid before adding it to the list of available races. A "Valid" Race is one that has a settings folder with a dictionary of correct values, along with a valid number of files that hold names. The values are listed below along with examples already in the program:
* 2 Files: 1 Setting and 1 name folder for non gendered name generation (EX: TBD)
* 3 Files: 1 Setting and 2 name folders for gendered name generation without last names (EX: Half Orcs)
* 4 Files: 1 Setting, 2 first name folders, and 1 last name folder (EX: Humans)
* 5 Files: 1 Setting, 2 first name, 1 last name preffix file, and 1 last name (Ex: Orcs)

If you want to create your own races to add, I would recommend modifying the examples in order to ensure things are formatted properly.

## Origins
Origins are similar to the races in that they require proper formatting in order to be valid. Simply copy one origin and modify it as you wish to add more.

## Files that are as easy
For almost all the other options it as simply as adding more data points to. For example, adding weapon types is as easy as just typing in more in the json file.
### The Exceptions
With the current way the program runs , ***buildings_types*** has caveats to being modified.
1. Any file added must have a corresponding .json added to "Building Type Names" folder. 
2. Currently you must also add a line of code corresponding to the naming convention in the "generateBuilding" function. You can either add you own custom naming convention, or simply do "building name = self.generateBuildingName()".

With those two details you should have no issue getting things to work. In general the building types do not affect what is printed to screen so feel free to simply re name them in the output sections rather than deep in the code in order to save time.