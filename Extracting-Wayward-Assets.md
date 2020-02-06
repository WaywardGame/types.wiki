The assets of Wayward (images, sounds, and compiled scripts) can be extracted for use in your own mods — for example, to create a new image for an item in your mod based on an existing item's image.

# Prerequisites
### [Node.js](https://nodejs.org)
You should already have this installed if you're doing mod development, but just in case, here's the link again.

### [asar](https://www.npmjs.com/package/asar)
**Install**: `npm install asar -g`

## Extracting
1. Navigate to Wayward's `app.asar` file. If you're on Windows, the command will be something like:  
`cd "C:\Program Files (x86)\Steam\steamapps\common\Wayward\resources"`

2. Extract the contents of the file:  
`asar extract app.asar app`

# Next: [Resources & Examples](./Resources-&-Examples)