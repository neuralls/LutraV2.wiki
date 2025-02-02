# Framework Dependency
```lua
local owner, branch = "neuralls", "main" -- change if you forked the repo

function Import(file: string, ...)
    local args = {...}  -- Capture all arguments as a table
    local folder, filename = "", file

    if file:find("/") then -- handle folders
        folder, filename = file:match("([^/]+)/(.+)")
    end

    -- Check if module is already loaded
    if typeof(args[1]) == "table" and args[1].Modules[filename] then
        return args[1].Modules[filename]
    end

    local url
    if folder ~= "" then
        url = ("https://raw.githubusercontent.com/%s/LutraV2/refs/heads/%s/%s/%s.lua"):format(owner, branch, folder, filename) -- folder
    else
        url = ("https://raw.githubusercontent.com/%s/LutraV2/refs/heads/%s/%s.lua"):format(owner, branch, filename) -- no folder
    end

    return loadstring(game:HttpGetAsync(url), filename)(unpack(args))
end
```
## Including the Framework
```lua
local Framework = Import("Framework", ImportFunction) -- Import function is to provide it to the libraries
```