Welcome to the Hypixel Cry LuaAPI wiki!

Currently wiki only for default branch

# Globals
- [player](https://github.com/Nekiplay/Hypixel-Cry/wiki/Player-Functions)
- [world](https://github.com/Nekiplay/Hypixel-Cry/wiki/World-Functions)

# registerClientTick
Registers a tick handler

**Example Usage:**
```lua
-- Example code showing how to use the function
local tick = 0
registerClientTick(function()
    tick = tick + 1
end)
```
