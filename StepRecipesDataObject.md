## StepRecipes Collection Data Object
### Brief:
This object represents the StepRecipes collections in the current user profile.

_This may not be an extensive list of properties._

The property name can be refered as follows:
`Function(x).Name`
- `Function(x)["Name"]`

If the property name starts with a digit, contains a space or is a reserved word you must use the ["Property"] syntax. See [Section 2.1 of the Lua manual for more information](https://www.lua.org/manual/5.1/manual.html#2.1)

### Properties:
 Name | Type  | Description
  -- | -- | -- 
:Parent(DataObject)       | [DataPools](DataPoolsDataObject)  |
:GetClass(DataObject)     | string | "StepRecipes"
:Children(DataObject)     | table | Returns a table of [StepRecipe](StepRecipeDataObject) Data Objects. these represent StepRecipe pool items.
Lock | string | lock state
No | number | Data Pool Index Number
Name | string | Name of the DataPool