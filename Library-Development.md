# Repository Library Development
When creating a library the repositiory, it's important to follow standardized naming conventions, provide detailed documentation, and ensure that the library integrates smoothly with the overall framework.

### File Header  
Each script should start with a comment that includes the file name and a description of its purpose. This helps identify the script and understand its functionality at a glance.

```lua
--[[ 
    file.lua
    Description: [Brief description of the script's purpose]
]]
```

---

### Framework Initialization  
To initialize the framework passed to the script, use the following pattern. It ensures that the framework is properly handled as a table.

```lua
-- Gets the arguments passed to the script and stores them as a table
local Framework = ({...})[1] or nil  -- Fetch the first argument (Framework)

-- General Usage:
-- Use loadstring() with the Framework passed as an argument to execute code
-- Example: loadstring(code)({Framework})

--[[ 
    Explanation:
    - ({...}) stores the arguments as a table.
    - [1] accesses the first argument (Framework).
    - The Framework must be a table, and the following check ensures it is.
]]

-- Check if the Framework is a table before continuing.
if typeof(Framework) ~= "table" then
    error("Framework not added: Invalid type")  -- Ensure framework is passed and is of type table
end
```

---

### Create table and reference it in Modules
```lua
local LibName = {}
Framework.Modules.LibName = LibName
```

---

### Grab library dependencies from the framework
```lua
-- These are native libraries
local services = Framework.Services
local signals  = Framework.Modules.SignalHandler
-- These are optional libraries
local FontManager = Import("FontManager", Framework)
local Utilities = Import("Utilities", Framework)
-- This works but is deprecated since Import returns the library if it exists
local Animations = Framework.Modules.Animations -- only works if the library was already imported with Import
```

---

### Library functionality
```lua
-- code
LibName.FuncName = function() end

--Having a unload function is required if the library loops or stores anything in the game, ex:
LibName.Names = {"Tom", "Harry", "Joe"-- Library table
LibName.unload = function() -- this function is called by framework when the unload function is called
    -- Do not destroy or disconnect instances or signals as the framework already does that if you've correctly used the framework
    table.foreach(LibName.Instances, Destroy)
    Framework.Modules.LibName = nil
    LibName = nil
end
```

---

### Return the library for use in the calling script
```lua
return LibName 
```
---

# Personal Libraries
Personal libraries are intended for individual use or smaller projects. They may not need to follow the repository guidelines but is good practice

The library should behave the same as the native libraries here, the difference is how you'll load it


There are many methods but this is the one that I use

```lua
    local externalLib = loadstring(game:HttpGetAsync("url"))({Framework})
```

```lua
-- Personal libraries are usually less formal
-- Focus on creating tools that work for your specific use case
-- You can choose whether to share these libraries with others
```

---

### Key Points:
- Use `({...})[1]` to access the first argument passed to the function.
- `loadstring(code)({Framework})` executes the code with the framework passed as a table.
- Always ensure the Framework is passed correctly and is a table before proceeding.
- Use `error()` to handle cases where the framework is not passed properly, ensuring your script handles failures gracefully.
- Add a unload function to remove library upvalues
- Use framework libraries for signal management and instances
