## Feature Data Object
### Brief:
This object represents the data for the selected feature.

_This may not be an extensive list of properties._

The property name can be refered as follows:
`Function(x).Name`
- `Function(x)["Name"]`

If the property name starts with a digit, contains a space or is a reserved word you must use the ["Property"] syntax. See [Section 2.1 of the Lua manual for more information](https://www.lua.org/manual/5.1/manual.html#2.1)

### Properties:
 Name | Type  | Description
  -- | -- | -- 
:Parent()       | [FeatureGroup](FeatureGroup) |
:GetClass()     | string | "Feature"
:Children()     | table | Returns a tables of nil objects?
Name | string | The feature group name
Pretty  | nil |
PresetMode  | nil |
AttribCount | number | 
LogChannels  | string | returns a number as a string