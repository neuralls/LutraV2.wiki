# Framework Dependency
```lua
local owner, branch = "neuralls", "main" -- if forked change to your project credentials

function Import(file: string, args)
    local folder, filename = "", file

    if file:find("/") then -- handle folders
        folder, filename = file:match("([^/]+)/(.+)")
    end

    if typeof(args) == "table" and args.Modules[filename] then -- check if module exists, if it does return it
        return args.Modules[filename]
    end

    local url
    if folder ~= "" then
        url = ("https://raw.githubusercontent.com/%s/LutraV2/refs/heads/%s/%s/%s.lua"):format(owner, branch, folder, filename) -- folder
    else
        url = ("https://raw.githubusercontent.com/%s/LutraV2/refs/heads/%s/%s.lua"):format(owner, branch, filename) -- no folder
    end

    return loadstring(game:HttpGetAsync(url), filename)(args or false) -- input url, use filename for debugging, pass arguments
end
```
## Including the Framework
```lua
local Framework = Import("Framework", ImportFunction) -- Import function is to provide it to the libraries
```