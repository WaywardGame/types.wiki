The `mod.json` file contains all the metadata for a mod. It describes the mod, it controls how the game will load the mod, it specifies what's in the mod, etc.

# Required Properties

#### `name`

#### `description`

#### `version`

#### `author`

# Content Properties
Each mod requires at least one kind of content. 

## Script Properties

#### `file` (required for scripts)

#### `waywardVersion` (required for scripts)

#### `multiplayer`

#### `allowUnlockingMilestones`

#### `unloadable`

## Other Content Properties

#### `languages`

#### `customizations`

#### `imageOverrides`

#### `stylesheets`

# Other Properties

#### `dependencies`

#### `tags`

#### `publishedFileId`

# Full Example
<sup>This example shows every single property.</sup>
```json
{
	"name": "Hello World",
	"description": "Says 'Hello World' in the console.",
	"version": "1.0.0",
	"author": "Yuudaari",
	
	"dependencies": [ "475429613" ],
	"tags": [ "User Interface" ],

	"file": "out/Mod",
	"waywardVersion": "2.8.0-beta",
	"multiplayer": "clientside",
	"unloadable": true,
	"allowUnlockingMilestones": true,
	
	"languages": [ "lang/english" ],
	"customizations": true,
	"stylesheets": [ "style/mod" ],
	"imageOverrides": true,
	
	"publishedFileId": "475429614"
}
```

# Next:
- [Script Mods](./Script-Mods) — Add content or tweak functionality with scripts.
- [Extracting Assets](./Extracting-Wayward-Assets) — Extracting the images, sounds, and other data from Wayward for reference and tweaking in mods.
- [Resources & Examples](./Resources-&-Examples) — Help channels and mod examples.