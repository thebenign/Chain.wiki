# Chain Namespace Overview  
All Chain related functions can be accessed through the `chain` table.
These are functions unique to Chain's ECS engine like creation and destruction of entities, special data structures, search and find features, and controlling the game environment.  
The main chain table can be accessed via the `main.lua` script (because it must be included here) and from any entity script you create.

## chain.register()  
This is the most important function to be familiar with. This function _is required_ at the top of all entity scripts.
When called, a reference to your script is passed to Chain so it can be registered in the system.
Chain also automatically creates a reference to the Chain table which can now be accessed in the environmental variable `chain` any time within the script.  

## chain.find()
This function allows various methods of finding instances of entities for which you do not have a direct reference.
Searches can be made by entity name, location in world, perimeter search, etc.  
The function returns a table of all instances which match the parameters and a total count.

## Data Objects
Some special data objects were created for Chain to further promote rapid game development.
Click the data objects to read more on their usage.
This list will continue to grow as the project expands
* Data Map
* SpriteDeck
* Vec2
* Chain Assign