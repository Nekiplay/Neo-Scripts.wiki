### `renderFilled(object)`
Draws a 3D filled block.

**Parameters:**
- `object` (table (x, y, z, red, green, blue, alpha, through_walls))

**Returns:**
- (boolean) Return true if successfully

**Example Usage:**
```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    local filled = {
        x = 0, y = 0, z = 0,
        red = 255, green = 0, blue = 0, alpha = 140,
        through_walls = false
    }
    context.renderFilled(filled)
end)
```

### `renderOutline(object)`
Draws a 3D outlined block.

**Parameters:**
- `object` (table (x, y, z, red, green, blue, alpha, through_walls))

**Returns:**
- (boolean) Return true if successfully

**Example Usage:**
```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    local outlined = {
        x = 0, y = 0, z = 0,
        red = 255, green = 0, blue = 0, alpha = 140,
        through_walls = false
    }
    context.renderOutline(outlined)
end)
```

### `renderLinesFromPoints(object)`
Draws a 3D line.

**Parameters:**
- `object` (table (red, green, blue, points))

**Returns:**
- (boolean) Return true if successfully

**Example Usage:**
```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    local line = {
        points = {
            [0] = { x = 0, y = 0, z = 0 },
            [1] = { x = 0, y = 1, z = 0 }
        },
        red = 255, green = 0, blue = 0, alpha = 140,
        line_width = 1, through_walls = true
    }
    context.renderLinesFromPoints(line)
end)
```

### `renderLineFromCursor(object)`
Draws a 3D line from cursor.

**Parameters:**
- `object` (table (x, y, z, line_width, red, green, blue))

**Returns:**
- (boolean) Return true if successfully

**Example Usage:**
```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    local line = {
        x = 0, y = 0, z = 0,
        red = 255, green = 0, blue = 0, alpha = 140,
        line_width = 1
    }
    context.renderLineFromCursor(line)
end)
```