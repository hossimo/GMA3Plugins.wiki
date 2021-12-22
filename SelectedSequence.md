## SelectedSequence() : [SequencesDataObject]
### Brief:
Returns the currently selected Sequence DataObject.

### Parameters:
 Name | Type  | Description | Optional
-- | -- | -- | --

### Returns:
Type | Description
-- | --
[SequenceDataObject] | selected sequence object

### Examples:
```lua
local function Main ()
 local seq = SelectedSequence()
 Echo("Selected Sequence Name: " .. seq["Name"])
 local cues = seq:Children()
 Printf("Cue 1 Name: " ..cues[1]["Name"]) -- OffCue
 Printf("Cue 1 Name: " ..cues[2]["Name"]) -- CueZero
 Printf("Cue 1 Name: " ..cues[3]["Name"]) -- First Actual Cue
end

return Main```