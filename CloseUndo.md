<!----- CloseUndo ----->
<a name="CloseUndo"></a>

## CloseUndo(object:undo) : boolean
### Breif:
Closes an undo object

### Paramiters:
 Name | Description | Optional
-- | -- | --
 object:undo  | An undo object created with `CreateUndo` |
 
### Returns:
boolean: true if closed
boolean: false if in use
...

### Examples:
```lua
local undo = CreateUndo()
Cmd("Store Cue 1", undo)
CloseUndo(undo)
```
