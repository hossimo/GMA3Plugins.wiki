## FeatureGroups Data Object
### Brief:
This object represents the data for the selected Feature Groups Collection.

_This may not be an extensive list of properties._

The property name can be refered as follows:
`Function(x).Name`
- `Function(x)["Name"]`

If the property name starts with a digit, contains a space or is a reserved word you must use the ["Property"] syntax. See [Section 2.1 of the Lua manual for more information](https://www.lua.org/manual/5.1/manual.html#2.1)

### Properties:
 Name | Type  | Description
  -- | -- | -- 
:Parent()       | [AttributeDefinations](AttributeDefinations) |
:GetClass()     | string | "FeatureGroup"
:Children()     | table | [Feature](Feature)
Name | string | The feature group name
Pretty  | string | Currently this parent item is always a empty string
PresetMode  | string | The default preset mode for this group.
AttribCount | nil | This parent object will always be nil?
LogChannels  | nil | This parent object will always be nil?