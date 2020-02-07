The following is a list of all valid tags for mods when uploading to the workshop, and what they mean. We reserve the right to update tags on our end in order to prevent abuse and miscategorization. 

## [Item](https://steamcommunity.com/workshop/browse/?appid=379210&requiredtags%5B%5D=Item)

This mod creates new items or modifies existing items in some way.

## [Creature](https://steamcommunity.com/workshop/browse/?appid=379210&requiredtags%5B%5D=Creature)

This mod creates new creatures or modifies existing creatures in some way.

## [Audio](https://steamcommunity.com/workshop/browse/?appid=379210&requiredtags%5B%5D=Audio)

This mod creates new sound effects and/or music or modifies existing audio in some way.

## [Doodad](https://steamcommunity.com/workshop/browse/?appid=379210&requiredtags%5B%5D=Doodad)

This mod creates new doodads or modifies existing doodads in some way.

## [Cheat](https://steamcommunity.com/workshop/browse/?appid=379210&requiredtags%5B%5D=Cheat)

This mod significantly modifies the game in a way that impacts the game's difficulty.

## [Language](https://steamcommunity.com/workshop/browse/?appid=379210&requiredtags%5B%5D=Language)

This mod creates a new translation or modifies existing language in some way, including those available in other mods. 

This tag is automatically applied to mods with [language files](./Languages-&-Extensions).

## [Terrain](https://steamcommunity.com/workshop/browse/?appid=379210&requiredtags%5B%5D=Terrain)

This mod creates new tiles or modifies existing terrain or tiles in some way.

## [Character](https://steamcommunity.com/workshop/browse/?appid=379210&requiredtags%5B%5D=Character)

This mod adds new stats, abilities, or functionality for players or modifies existing character functionality in some way. 

This tag is automatically applied if your modification uses [customizations.json](./Customizations).

## [User Interface](https://steamcommunity.com/workshop/browse/?appid=379210&requiredtags%5B%5D=User+Interface)

This mod creates new dialogs or modifies existing dialogs or other GUI/HUD elements.

## [Multiplayer](https://steamcommunity.com/workshop/browse/?appid=379210&requiredtags%5B%5D=Multiplayer)

This mod has been tagged as multiplayer compatible, meaning it can work in multiplayer modes. 

This is automatically added when the mod is internally considered a multiplayer-compatible mod — either mods that have no [scripts](./Script-Mods) but do have [customizations](./Customizations), or mods that do have [scripts](./Script-Mods), but have set `"multiplayer": "compatible"` in their [mod.json](./mod.json).

## [Clientside](https://steamcommunity.com/workshop/browse/?appid=379210&requiredtags%5B%5D=Clientside)

This mod has been tagged as a clientside mod, meaning it can work in multiplayer modes for just a single user and does not require the host or other users to run it. 

This is automatically added when the mod is internally considered a clientside mod — either mods that have no [scripts](./Script-Mods) or [customizations](./Customizations), or mods that do have [scripts](./Script-Mods), but have set `"multiplayer": "clientside"` in their [mod.json](./mod.json).

## [Serverside](https://steamcommunity.com/workshop/browse/?appid=379210&requiredtags%5B%5D=Serverside)

This mod has been tagged as a serverside mod, meaning it will only be loadable on dedicated servers.

This is automatically added for mods that have set `"multiplayer": "serverside"` in their [mod.json](./mod.json).