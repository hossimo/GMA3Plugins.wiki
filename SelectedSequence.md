## SelectedSequence() : [SequencesDataObject]
### Brief:
Returns the currently selected Sequence DataObject.

### Parameters:
 Name | Type  | Description | Optional
-- | -- | -- | --

### Returns:
Type | Description
-- | --
[SequenceDataObject](SequenceDataObject) | selected sequence object

### Examples:
```lua
 local seq = SelectedSequence()
 Echo("Selected Sequence Name: " .. seq["Name"])
 local cues = seq:Children()
 Printf("Cue[1] Name: " ..cues[1]["Name"]) -- OffCue
 Printf("Cue[2] Name: " ..cues[2]["Name"]) -- CueZero
 Printf("Cue[3] Name: " ..cues[3]["Name"]) -- First Actual Cue
```