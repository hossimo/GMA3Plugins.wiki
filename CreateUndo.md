<!----- CreateUndo ----->
<a name="CreateUndo"></a>

## CreateUndo(string:description) : object
### Breif:
Creates an undo object

### Paramiters:
 Name | Description | Optional
-- | -- | --
 string:description  | undo Description |
 
### Returns:
Object: Undo

### Examples:
```lua
local undo = CreateUndo("Undo Store Cue 1")
Cmd("Store Cue 1", undo)
local result = CloseUndo(undo)
```
