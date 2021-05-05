## CmdIndirect(string:command, [object:undo]) : string
### Brief:
Enters a command on the command line with an optional undo object. Using CmdIndirect() will cause the command to execute from the context of the Main Task and not the calling script. Use this method of calling commands when the UI may be used.

### Parameters:
 Name | Description | Optional
-- | -- | --
 string:command  | A command line string |
 object:undo | An Undo session Object | ✔

### Returns:
string: "Ok"
string: "Syntax Error"
string: "Illegal Command"
...

### Examples:
```lua
CmdIndirect("Fixture 1 thru 36")
```

```lua
local undo = CreateUndo()
CmdIndirect("Store Cue 1", undo)
CloseUndo(undo)
```
