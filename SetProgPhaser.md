## SetProgPhaser(number: uichannelindex, table: options) : nil
### Brief:
🛑 THIS IS NOT TESTED OR COMPLEATED 🛑

### Paramiters:
 Name | Description | Optional
-- | -- | --
 number : uichannelindex  | a thing |
 table : options | an optional thing |

### Returns:
nil

### Examples:
```lua
    local index = nil   --number
    local table = {
        fade = 5,       --all optional?
        delay = 10,
        speed = 30,
        ["repeat"]= 1,
        phase=360,
        preset=nil,
        {
            cfindex = nil,
            preset = nil,
            trans = nil,
            width = nil,
            accel = nil,
            decel = nil,
            rel = nil,
            abs = nil,
        }
    }
    SetProgPhaser(index , table)
```

<!-- 
⚠ Warning
🛑 Error
❓ Question
✔ Optional
-->