Levels are well... levels. In this context, they refer to any rooms the player can access. There are 29 main levels accessible from the map and 7 sub-levels that appear within levels.

# Level Numbering
Levels in this game aren't numbered as straightforwardly as you'd think. Each level on the map has a spot number in increasing order, which is used to determine the world number and level number of each level spot. The world number and level number are then added together (see equation below) to determine the level's ID. The ID itself is used to determine the level's ROM location, tileset, music, etc.

Level ID Equation: `(WorldNumber*4)+LevelNumber`

## Hardcoded Properties
### Castles
The 4th level of every world is hardcoded to be a castle. They will always play the castle intro cutscene when entered, and upon completion they will add a destroyed castle sprite to the map and become inaccessible.
### Ghost Houses
Which levels have the ghost intro is hardcoded in [PRG bank](https://github.com/palaceswitcher/SMW-NES-Disassembly/wiki/Banks#prg-banks) 41.
### Yoshi Houses
Whether a level is considered a Yoshi House is determined by whether or not its level spot number is in the list of Yoshi House spots. Levels that are treated as Yoshi houses will have whatever world and level number assigned to them (All of them in this game are set to 1-1.) overridden and will be treated as level 8-1, or level ID 28.\
Interestingly enough, there are 7 entries in the Yoshi House table, despite there only being 3 of them used in-game. This could suggest that every world in the game was intended to have a Yoshi house.

Yoshi House Table: `52C86 - 52C8C (Bank 41, $AC86 - $AC8C)`