# Initalizing the framework
```lua
local owner, branch = "neuralls", "main"

function Import(file: string, args)
    local folder, filename = "", file

    if file:find("/") then
        folder, filename = file:match("([^/]+)/(.+)")
    end

    if typeof(args) == "table" and args.Modules[filename] then -- check if module exists, if it does return it
        return args.Modules[filename]
    end

    local url
    if folder ~= "" then
        url = ("https://raw.githubusercontent.com/%s/LutraV2/refs/heads/%s/%s/%s.lua"):format(owner, branch, folder, filename)
    else
        url = ("https://raw.githubusercontent.com/%s/LutraV2/refs/heads/%s/%s.lua"):format(owner, branch, filename)
    end

    return loadstring(game:HttpGetAsync(url), filename)(args or false)
end
```
## Including the Framework
```lua
local Framework = Import("Framework", ImportFunction) -- Import function is to provide it to the libraries
```