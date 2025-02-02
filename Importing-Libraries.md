# Import the library
```lua
local Utils = Import("Libraries/Utilities", FrameworkVariable)
```
If the library supports it configure the settings by adding another parameter (see library documentation) to the import function 
```lua
local Library = Import("Libraries/Name", FrameworkVariable, {settings})

```
## Usage
```lua
Library.Function(param1,param2,etc)
```