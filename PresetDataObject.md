## Preset Data Object
### Brief:
This object represents a spacific Preset Pool item

_This may not be an extensive list of properties._

The property name can be refered as follows:
`Function(x).Name`
- `Function(x)["Name"]`

If the property name starts with a digit, contains a space or is a reserved word you must use the ["Property"] syntax. See [Section 2.1 of the Lua manual for more information](https://www.lua.org/manual/5.1/manual.html#2.1)

### Properties:
 Name | Type  | Description
  -- | -- | -- 
:Parent()       | [PresetPools](PresetPoolsDataObject)  |
:GetClass()     | string | "Preset" 
:Children()     | nil | 
Lock | string | lock state
No | number | Data Pool Index Number
Name | string | Name of the preset Pool Item
Scribble | [Scribble](ScribbleDataObject) | 
Appearance | [Appearance](AppearanceDataObject) | Can Store one but not sure it's used?
InputFilter | various | returns a data object to the input filter type for, for example [World](WorldDataObject) or [Filter](FilterDataObject).
PartMode | string | number | e.g. "Default" or 1
