HostOS
## HostOS() : string
### Brief:
Returns the current operating system

### Paramiters:
 Name | Description | Optional
-- | -- | --

### Returns:
string: "Windows" if on Windows
string: "Linux" if on Console
string: "Mac" if on MacOS
...

### Examples:
```lua
local currentOS = HostOS()
Echo("OS = " .. currentOS)
```