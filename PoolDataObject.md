## Pool Data Object
### Brief:
This object represents Pool Items in the current user profile.

_This may not be an extensive list of properties._

The property name can be refered as follows:
`Function(x).Name`
- `Function(x)["Name"]`

If the property name starts with a digit, contains a space or is a reserved word you must use the ["Property"] syntax. See [Section 2.1 of the Lua manual for more information](https://www.lua.org/manual/5.1/manual.html#2.1)

### Properties:
 Name | Type  | Description
  -- | -- | -- 
:Parent(DataObject)       | [DataPools](DataPoolsDataObject)  |
:GetClass(DataObject)     | string | "Pool" 
:Children(DataObject)     | table | Returns a table of pool collections items listed below.
Lock | string | lock state
No | number | Data Pool Index Number
Name | string | Name of the DataPool

### Children:

* [1] [Worlds](WorldsDataObject)
* [2] [Filters](FiltersDataObject)
* [3] [PresetPools](PresetPoolsDataObject)
* [4] [Groups](GroupsDataObject)
* [5] [Sequences](SequencesDataObject)
* [6] [Plugins](PluginsDataObject)
* [7] [Macros](MacrosDataObject)
* [8] [StepRecipes](StepRecipesDataObject)
* [9] [MaTricks](MaTricksDataObject)
* [10] [Configurations](ConfigurationsDataObject)
* [11] [Pages](PagesDataObject)
* [12] [Layouts](LayoutsDataObject)
* [13] [Timecodes](TimecodesDataObject)
