# get(url, timeout)
Registers a tick handler

**Parameters:**
- `url` (string).
- `timeout` (number).

**Example Usage:**
```lua
-- Example code showing how to use the function
local response = http.get("http://ip-api.com/json/24.48.0.1", 5000)
local js = json.parse(response)
player.addMessage(js.country)
```

# get_with_headers(url, headers)
Registers a tick handler

**Parameters:**
- `url` (string).
- `headers` (table).

**Example Usage:**
```lua
-- Example code showing how to use the function
local headers = {["User-Agent"] = "LuaJ-HTTP-Client/1.0"}
local response = http.get_with_headers("http://ip-api.com/json/24.48.0.1", headers)
local js = json.parse(response)
player.addMessage(js.country)
```

# get_async_callback(url, function(response, error))
Registers a tick handler

**Parameters:**
- `url` (string).
- `function` (function).

**Example Usage:**
```lua
-- Example code showing how to use the function
http.get_async_callback("http://ip-api.com/json/88.88.88.88", function(response, error)
    if error then
        print("Error:", error)
    else
        local js = json.parse(response)
        player.addMessage(js.country)
    end
end)
```

# get_async_with_headers_callback(url, headers, function(response, error))
Registers a tick handler

**Parameters:**
- `url` (string).
- `function` (function).

**Example Usage:**
```lua
-- Example code showing how to use the function
local headers = {["User-Agent"] = "LuaJ-HTTP-Client/1.0"}
http.get_async_with_headers_callback("http://ip-api.com/json/88.88.88.88", headers, function(response, error)
    if error then
        print("Error:", error)
    else
        local js = json.parse(response)
        player.addMessage(js.country)
    end
end)
```