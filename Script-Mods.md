Wayward is written in [TypeScript](https://www.typescriptlang.org/index.html), a strongly-typed superset of JavaScript. This means that mods will use TypeScript as well, working against the base-game code.

<sup>This guide will use Windows for commands. For command examples with macOS and Linux, see the [Mod Setup Examples](./-mod-create-&-update#example-usage).</sup>

# Table of Contents

1. [Setting up a script mod](#setting-up-a-script-mod)
    - [What gets generated?](#what-gets-generated)
2. [Updating to a new Wayward version](#updating-to-a-new-wayward-version)
    - [Switching Wayward versions](#switching-wayward-versions)
    - [Updating to the installed version](#updating-to-the-installed-version)
3. [Hello World Example](#hello-world-example) (todo!)

# Setting up a script mod
In a console, simply run a command to set up your mod. For more information on this command, see [this guide](./-mod-create-&-update).
```bat
cd "C:/Program Files (x86)/Steam/steamapps/common/Wayward/mods"
..\wayward.cmd +mod create HelloWorld +script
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
Checking/updating types version...
Now on types version 2.9.0-beta
```

This command automatically sets up your new mod to work with the latest version of Wayward.

## What gets generated?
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

# Updating to a new Wayward version

Changing your mod to use a different Wayward version is easy, all it takes is a single command after switching to the version you want to use.

## Switching Wayward versions

- If you want to update your mod to the latest version, simply update Wayward on Steam, then run the above command.
- If you want to make a mod for an older version of Wayward, [switch to an older branch (at least 2.8.0)](https://steamcommunity.com/sharedfiles/filedetails/?id=721479594), then run the above command.
- If you want to make a mod that works with the development version of Wayward, [switch to the Development Branch](https://steamcommunity.com/sharedfiles/filedetails/?id=721479594), then run the above command.

## Updating to the installed version
In a console, run commands such as:
```bat
cd "C:/Program Files (x86)/Steam/steamapps/common/Wayward/mods"
..\wayward.cmd +mod update HelloWorld
```
Example output:
```
Checking/updating types version...
tsconfig.json: updated target to es2019
Now on types version 2.9.0-beta
```


# "Hello World" Example

(todo)