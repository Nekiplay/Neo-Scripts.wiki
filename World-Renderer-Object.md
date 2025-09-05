### `renderFilled(object)`
Gets information about a block by coordinates.

**Parameters:**
- `object` (table (x, y, z, red, green, blue, alpha, through_walls))

**Returns:**
- (boolean) Return true if successfully

**Example Usage:**
```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    local filled = {
        x = 0,
        y = 0,
        z = 0,
        red = 255, green = 0, blue = 0, alpha = 140,
        through_walls = false
    }
    context.renderFilled(filled)
end)
```