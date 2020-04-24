## Timer(function: onTick, number:interval, number: max_count[, function:cleanup][, userdata:context]) : nil
### Brief:
⚠ Needs more information ⚠

### Paramiters:
 Name | Type  | Description | Optional
-- | -- | -- | --
onTick  | function | a global function to call each tick |
interval | number | the minimum time between calls |
max_count | number | The number of times to call the function 🛑 **MUST BE AN INT** probably some iEEE-754 conversion error but entering a int value will probably result in the billions! 🛑|
cleanup | function | ⚠ Not sure what this does. figures it called this function completion but it does not seem to work | ✔
context | userdata | ⚠ Not sure what this should be, perhaps a display_handle? nil works though.| ✔

### Returns:
Type | Description
-- | --

### Examples:
```lua
local function Main(display_handle,argument)
    Timer(Tick, 0.5, 5, nil, nil)
end

-- function must be global?
function Tick()
    Echo("onTick")
end
```