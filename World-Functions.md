### `getBlock(x, y, z)`
Gets information about a block by coordinates.

**Parameters:**
- `x` (number) - X cordinate.
- `y` (number) - Y cordinate.
- `z` (number) - Z cordinate.

**Returns:**
- ([BlockData](https://github.com/Nekiplay/Hypixel-Cry/wiki/DataTypes#blockdata)) Return block information

**Example Usage:**
```lua
-- Example code showing how to use the function
local blockInfo = world.getBlock("1, 1, 1")
```