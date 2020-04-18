<a name="DelVar"></a>

## DelVar(object:variables, string "varName") : bool
### Paramiters:
 Name | Description | Optional
-- | -- | --
 object:Variables  |  A referance to Variables Object. e.g. GlobalVars(), PluginVars(), AddonVars(), UserVars()   |
 string: Variable Name | The name of the variable |

### Returns:
bool: success

### Examples:
```lua
local userVar = UserVars()
local setSuccess = SetVar(userVar, "COUNTER", 42)
local result = GetVar(userVar, "COUNTER") -- result = 42
local delSuccess = DelVar(userVar, "COUNTER") 
```
<!--  DelVar -->
