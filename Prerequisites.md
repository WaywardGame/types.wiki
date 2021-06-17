## [Node.js](https://nodejs.org) (required)
Node.js will be used by Wayward to install the latest version of the Wayward "types" (used to compile your mod & give you errors, hints, & suggestions through VSCode).
<sub>Installing Node.js will prompt you to install Python, Visual Studio Build Tools, and Chocolatey. These are not necessary to install for Wayward modding.</sub>

## [VSCode](https://code.visualstudio.com/) (recommended)
VSCode is a light-weight IDE that has very good TypeScript support.
Technically VSCode is not required to build a Wayward mod, but it's highly recommended, and this guide will assume you have it.

## [TypeScript](http://www.typescriptlang.org) (required)
**Install**: `npm install typescript -g`  
<sub>This can be done in VSCode (Terminal > New Terminal), or if your IDE doesn't support it, you can use a Command Prompt.</sub>

## [Wayward Schemas](https://marketplace.visualstudio.com/items?itemName=Aarilight.wayward-schemas) (recommended)
- Adds schemas (hints, explanations, and errors) for JSON files used in mods.
- Adds syntax highlighting for translation interpolation in all JSON-with-comments files. (Files matching `/lang/file.json` are loaded as that type)

**Install**: Search for "Wayward Schemas" in the "Extensions" tab of VSCode.  
<sub>If you're not using VSCode, you can feel free to extract our schemas or textmate grammar injection from [the repository](https://github.com/WaywardGame/wayward-schemas) and use them in another editor/IDE.</sub>

# Next: [`+mod create` & `+mod update`](./mod-create-&-update)