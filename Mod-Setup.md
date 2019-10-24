Setting up a Wayward mod is relatively straightforward. This was the case before, but moreso as of 2.8 when the mod generation and updating commands were added. Now, the game will generate all the necessary files for you.

**Note**: This guide will use `wayward.cmd` for Wayward commands. However, on other operating systems, `wayward.cmd` doesn't exist and you will need to use the bare `wayward` instead.

## Prerequisites
[Node.js](https://nodejs.org) _must_ be installed on your computer.

## +mod create
`wayward.cmd +mod create <path> <...options>`  
Generates a mod from scratch, or generates new content templates in an existing mod. The command must be run with at least one content type argument.

### Content Types
- `+script` — Generates a script. This includes a TypeScript mod class `src/Mod.ts` and a `tsconfig.json`.
- `+language` — Generates a language at `lang/english.json` by default.
- `+customizations` — Generates customizations at `customizations.json`.
- `+imageOverrides` — Generates image overrides at `imageOverrides.json`.
- `+stylesheet` — Generates a stylesheet at `style/mod.css`.

The `mod.json` file will be updated automatically with the new additions.

### Other Options
- `+name <text>` — Sets the name of the mod the `mod.json` and `README.md`. In-game the mod will be referred to as this name.
- `+version <version>` — Sets the mod's version in the `mod.json`. You can currently put anything in here, but we recommend following [semver](https://semver.org/) in case the value is eventually restricted.
- `+description <text>` — Sets the description of the mod in the `mod.json`. The description will appear in-game as a tooltip when a user hovers over the mod.
- `+author <text>` — Sets the author(s) of the mod in the `mod.json`. This will appear in the same tooltip.
- `+className <text>` — Sets the name of the mod class in `src/Mod.ts`.

## +mod update
`wayward.cmd +mod update <path>`  
Updates your mod to the currently-installed Wayward version. This is only useful if you have scripts.