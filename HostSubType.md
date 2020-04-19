## HostSubType() : string
### Brief:
⚠ __Need more information__ ⚠
if on MA hardware retunrs the type of hardware. Only tested on MA3 Light could use more details for other hardware types (PU, CompactXT )
### Paramiters:
 Name | Description | Optional
-- | -- | --

### Returns:
string: "Undefinded" if onPC
string: "Light" if on a grandMA3 Light
...

### Examples:
```lua
local consoleType = HostSubType()
if consoleType == "Undefined" then
    Echo("This is onPC or unknown")
else
    Echo("This is on a " .. consoleType)
end
```