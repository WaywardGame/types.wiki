Wayward is written in [TypeScript](https://www.typescriptlang.org/index.html), a strongly-typed superset of JavaScript. This means that mods will use TypeScript as well, working against the base-game code.

# Setting Up a Script Mod
<sup>This section will use Windows. For general examples with macOS and Linux, see the [Mod Setup Examples](./-mod-create-&-update#example-usage).</sup>
```bat
cd "C:/Program Files (x86)/Steam/steamapps/common/Wayward/mods"
"../wayward.cmd" +mod create HelloWorld +script
```
Example output:
```
Creating mod...
tsconfig.json: created
src/Mod.ts: created
README.md: created
.gitignore: created
mod.json: merged new properties
Initialized mod
Updating types version...
Updated to 2.8.0-beta
```

In the `mods` folder, you should now see a `HelloWorld` folder which contains the following folders and files:
```
node_modules
src
.gitignore
mod.json
README.md
tsconfig.json
```

#### `node_modules`
Contains data that tells TypeScript about the stuff that's in the base game, stuff that you can import and mess with. Never edit the files in this folder. To update them to the latest version, run [`+mod update`](./-mod-create-&-update#mod-update).

#### `src/Mod.ts`
This is the TypeScript class file for your mod. To the game, it is the equivalent of your mod. With it, you can hook into base-game functionality and register new parts of the game.

#### `.gitignore`
To make a mod, we recommend using [git](https://git-scm.com/). Git is version-control software, it basically means that you can save snapshots of your mod's code at any time, to be able to roll back to that version later. Many, many developers, organisations, etc use git, and one of the best places to publish the source code for your mod is right here, [GitHub](https://github.com/). 

This file is a file for git — basically, it hides the `node_modules` and `out` folders from git, so that only your source code is snapshotted, or "committed".

#### [`mod.json`](./mod.json)
Contains metadata for your mod. For example, its name, description, version, what's in the mod, etc.

#### `README.md`
This "readme" is a markdown file for your mod. Usually you use a file like this to describe what your mod is and does. If you're publishing your mod's source code to GitHub, the file will be on the front page of your repository, public to all.

#### `tsconfig.json`
Used to compile your TypeScript code. For more on `tsconfig.json`, see the [official TypeScript documentation](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html).

# "Hello World" Example

(todo)