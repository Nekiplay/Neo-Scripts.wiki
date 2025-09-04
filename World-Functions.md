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
local blockInfo = world.getBlock(1, 1, 1)
```

### `setBlock(x, y, z, id)`
Sets the block to the desired coordinates.

**Parameters:**
- `x` (number) - X cordinate.
- `y` (number) - Y cordinate.
- `z` (number) - Z cordinate.
- `id` (number) - Raw block id.

**Example Usage:**
```lua
-- Example code showing how to use the function
world.setBlock(1, 1, 1, 1) -- Set stone to 1, 1, 1
```