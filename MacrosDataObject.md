## Macros Collection Data Object
### Brief:
This object represents the Macros collections in the current user profile.

_This may not be an extensive list of properties._

The property name can be refered as follows:
`Function(x).Name`
- `Function(x)["Name"]`

If the property name starts with a digit, contains a space or is a reserved word you must use the ["Property"] syntax. See [Section 2.1 of the Lua manual for more information](https://www.lua.org/manual/5.1/manual.html#2.1)

### Methods:
 Name | Returns | Description
  -- | -- | -- 
:Parent(DataObject)       | [DataPools](DataPoolsDataObject)  |
:GetClass(DataObject)     | string                            | "Macros"
:Children(DataObject)     | table                             | Returns a table of [Macro](MacroDataObject) Data Objects. these represent Macro pool items.
:Create(int)              | DataObject                        | create a macro object at index of int
:Aquire()                 | ❓More info                      |❓ 
:Resize(int);             | ❓More info                      |❓

### Properties:
 Name | Type  | Description
  -- | -- | -- 
Lock | string | lock state
No | number | Data Pool Index Number
Name | string | Name of the DataPool