# Include the library
```lua
local Utils = Import("Libraries/Utilities", FrameworkVariable)
```
If the library supports it configure the settings by adding another parameter (see lib documentation) to the import function 
```lua
local Utils = Import("Libraries/Utilities", FrameworkVariable, {settings})

```
## Usage
```lua
Utils.Function(param1,param2,etc)
```