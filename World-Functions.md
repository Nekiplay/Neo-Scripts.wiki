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

### `getBlock(table)`
Gets information about a block by coordinates.

**Parameters:**
- `table` (table) - Table of cordinates.

**Returns:**
- ([BlockData](https://github.com/Nekiplay/Hypixel-Cry/wiki/DataTypes#blockdata)) Return block information

**Example Usage:**
```lua
-- Example code showing how to use the function
local blockPos = {
    x = 0,
    y = 0,
    z = 0,
}

local blockInfo = world.getBlock(blockPos)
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

### `setBlock(table)`
Sets the block to the desired coordinates.

**Parameters:**
- `table` (table) - Table of cordinates and block id.

**Returns:**
- (boolean) Return true if successful

**Example Usage:**
```lua
-- Example code showing how to use the function
local blockData = {
    x = 0,
    y = 0,
    z = 0,
    id = 1,
}

world.setBlock(blockData)
```

### `getEntities()`
Returns a list of entities.

**Returns:**
- ([list of entitites](https://github.com/Nekiplay/Hypixel-Cry/wiki/DataTypes#entitydata)) Return table (list) of entities

**Example Usage:**
```lua
-- Example code showing how to use the function
local entities = world.getEntities()

for index, entity in ipairs(entities) do
    if entity ~= nil then
        local entityName = entity.name
        local entityId = entity.id
        
        print(string.format("Entity %d: %s", 
              index, entityName))
    end
end
```

### `getRotation(x, y, z)`
Get yaw and pitch for 3d cordinates.

**Parameters:**
- `x` (number) - X cordinate.
- `y` (number) - Y cordinate.
- `z` (number) - Z cordinate.

**Returns:**
- (table) Return table (yaw, pitch)

**Example Usage:**
```lua
-- Example code showing how to use the function
local rotation = world.getRotation(1, 1, 1)
player.setRotation(rotation.yaw, rotation.pitch)
```