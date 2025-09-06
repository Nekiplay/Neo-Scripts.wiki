Welcome to the Hypixel Cry LuaAPI wiki!

Currently wiki only for default branch

# Variables
- [player](https://github.com/Nekiplay/Hypixel-Cry/wiki/Player-Functions)
- [world](https://github.com/Nekiplay/Hypixel-Cry/wiki/World-Functions)

# Libs
- [http](https://github.com/Nekiplay/Hypixel-Cry/wiki/Http-functions)

# registerClientTick(function)
Registers a tick handler

**Parameters:**
- `function` (function).

**Example Usage:**
```lua
-- Example code showing how to use the function
local tick = 0
registerClientTick(function()
    tick = tick + 1
end)
```

# registerWorldRenderer(function(context))
Registers a world renderer handler

**Parameters:**
- `function` (function ([WorldRendererObject](https://github.com/Nekiplay/Hypixel-Cry/wiki/World-Renderer-Functions))).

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
