Memory banks, often referred to simply as banks, are an essential part of effective memory management for larger NES games. Through the use of bank switching mappers, different chunks of program or graphical data, referred to as PRG and CHR banks respectively, can be dynamically swapped out when needed. In SMW NES, PRG banks are always divided into 8K, and outside of the overworld, where background banks are 2K, the CHR is divided into 1K banks for both sprites and background tiles.\
\
Info on each PRG bank can be found below. Note that ROM locations exclude the 16-byte iNES header, so if your hex editor includes the header, as most do, you'll have to add hex `$10` to each address.

## PRG Banks
|[Bank Number(s)](# "Bank number(s), in decimal")|[Address](# "The CPU address used by the bank(s)")|[Location](# "The ROM address, excluding the header")|Purpose|
|-|-|-|-|
|0 - 27|`8000/each`|`00000-37FFF`|Level Data.|
|28 - 35|`8000/each`|`38000-47FFF`|Level Tileset Data.|
|36|`C000-DFFF`|`48000-4A00F`|Player Sprite Mappings & Animation Data / [Special Warp](engine/warps#special) Data.|
|37|`8000-9FFF`|`4A000-4BFFF`|Various objects.|
|38|`8000-9FFF`|`4C000-4DFFF`|Unused tilesets, interrupted by potentially duplicate code.|
|39|`E000-FFFF`|`4E000-4FFFF`|Collision and tile behavior.|
|40|`N/A`|`52000-53FFF`|Empty.|
|41|`A000-BFFF`|`52000-53FFF`|Various [Game Mode 0](/engine/game_mode) stuff|.
|42|`8000-9FFF`|`54000-55FFF`|8x8 Tilemaps & Overworld Data.|
|43|`8000-9FFF`|`56000-57FFF`|Bonus level tileset, padded.|
|44|`8000-9FFF`|`58000-59FFF`|Title Screen & Map Tilesets.|
|45|`8000-9FFF`|`5A000-5BFFF`|Title Screen Level Data.|
|46|`8000-9FFF`|`5C000-5DFFF`|Overworld Map Tile Data.|
|47|`C000-DFFF`|`5E000-5FFFF`|Sprite Tile Attributes (Per bank).|
|48|`8000-9FFF`|`60000-61FFF`|Various objects.|
|49|`8000-9FFF`|`62000-63FFF`|Various objects.|
|50|`8000-9FFF`|`64000-65FFF`|Various objects.|
|51|`E000-FFFF`|`66000-67FFF`|Movement data for various objects.|
|52|`A000-BFFF`|`68000-69FFF`|OAM handler.|
|53|`8000-9FFF`|`6A000-6BFFF`|Various object.|
|54|`A000-BFFF`|`6C000-6DFFF`|Object handler.|
|55|`8000-9FFF`|`6E000-6FFFF`|Various objects.|
|56|`8000-9FFF`|`70000-71FFF`|Various objects.|
|57|`A000-BFFF`|`72000-73FFF`|Player control code.|
|58 - 59|`8000-BFFF`|`74000-77FFF`|Sound driver & sound data.|
|60|`8000-9FFF`|`78000-79FFF`|Unknown and likely unused. Mainly padded with the sound driver.|
|61|`A000-BFFF`|`7A000-7BFFF`|Level handler.|
|62|`C000-DFFF`|`7C000-7DFFF`|Unknown and likely unused. Some sort of data bank.|
|63|`E000-FFFF`|`7E000-7FFFF`|Core game engine. Contains main loop, handles NMIs, etc.|