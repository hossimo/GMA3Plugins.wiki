## GetPathOverrideFor(string:research | string:drive) : string
### Brief:
Returns the path of the desired directory.

### Paramiters:
 Name | Description | Optional
-- | -- | --
string:research | name of desired directory | none
String:drive | drive.path | none

### Returns:
path : string "Drive\xx\xxx" on Windows


### Examples:
```lua
local importBackups = GetPathOverrideFor("backups",drive.path)
E(importBackups) -- "G:\grandMA3\shared\backups"
```