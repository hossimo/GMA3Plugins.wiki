## Group Data Object
### Brief:
This object represents the Group Pool item in the current user profile.

_This may not be an extensive list of properties._

The property name can be refered as follows:
`Function(x).Name`
- `Function(x)["Name"]`

If the property name starts with a digit, contains a space or is a reserved word you must use the ["Property"] syntax. See [Section 2.1 of the Lua manual for more information](https://www.lua.org/manual/5.1/manual.html#2.1)

### Properties:
 Name | Type  | Description
  -- | -- | -- 
:Parent(DataObject)       | [Pool](PoolsDataObject)  |
:GetClass(DataObject)     | string | "Group"
:Children(DataObject)     | nil | 
Lock | string | lock state
No | number | Data Pool Index Number
Name | string | Name of the DataPool
Scribble | [Scribble](ScribbleDataObject) | 
Appearance | [Appearance](AppearanceDataObject) |
Mode | string | "None", "Positive", "Negitive", "Scaling", "Additive"
Master | TBD | Not sure the name for the Master