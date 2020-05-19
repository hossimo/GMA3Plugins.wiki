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

* [1] [Worlds](PresetsDataObject) -> World
* [2] [Filters](PresetsDataObject) -> Filter
* [3] [PresetPools](PresetsDataObject) -> Presets -> Preset
* [4] [Groups](PresetsDataObject) -> Group
* [5] [Sequences](PresetsDataObject) -> Sequence -> Cues -> Part
* [6] [Plugins](PresetsDataObject) -> Plugin -> ComponentLua
* [7] [Macros](PresetsDataObject) -> Macro -> MacroLine
* [8] [StepRecipes](PresetsDataObject) -> StepRecipe -> StepRecipeStep
* [9] [MaTricks](PresetsDataObject)
* [10] [Configurations](PresetsDataObject) -> Configuration -> ConfigurationEntry
* [11] [Pages](PresetsDataObject) -> Page -> Exec
* [12] [Layouts](PresetsDataObject) -> Layout -> Element
* [13] [Timecodes](PresetsDataObject) -> Timecode -> TrackGroup -> Track -> TrackRange -> CmdSubTrack -> CmdEvent
