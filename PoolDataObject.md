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
:Parent()       | [DataPools](DataPoolsDataObject)  |
:GetClass()     | string | "Pool" 
:Children()     | table | Returns a table of pool collections items listed below.
Lock | string | lock state
No | number | Data Pool Index Number
Name | string | Name of the DataPool

### Children:

* [1] [Worlds](WorldsDataObject) -> [World](WorldDataObject)
* [2] [Filters](FiltersDataObject) -> [Filter](FilterDataObject)
* [3] [PresetPools](PresetPoolsDataObject) -> [Presets](PresetsDataObject) -> [Preset](PresetDataObject)
* [4] [Groups](GroupsDataObject) -> [Group](GroupDataObject)
* [5] [Sequences](SequencesDataObject) -> [Sequence](SequenceDataObject) -> [Cues](CuesDataObject) -> [Part](PartDataObject)
* [6] [Plugins](PluginsDataObject) -> [Plugin](PluginDataObject) -> [ComponentLua](ComponentLuaDataObject)
* [7] [Macros](MacrosDataObject) -> [Macro](MacroDataObject) -> [MacroLine](MacroLineDataObject)
* [8] [StepRecipes](StepRecipesDataObject) -> [StepRecipe](StepRecipeDataObject) -> [StepRecipeStep](StepRecipeStepDataObject)
* [9] [MaTricks](MaTricksDataObject)
* [10] [Configurations](ConfigurationsDataObject) -> [Configuration](ConfigurationDataObject) -> [ConfigurationEntry](ConfigurationEntryDataObject)
* [11] [Pages](PagesDataObject) -> [Page](PageDataObject) -> [Exec](ExecDataObject)
* [12] [Layouts](LayoutsDataObject) -> [Layout](LayoutDataObject) -> [Element](ElementDataObject)
* [13] [Timecodes](TimecodesDataObject) -> [Timecode](TimecodeDataObject) -> [TrackGroup](TrackGroupDataObject) -> [Track](TrackDataObject) -> [TrackRange](TrackRangeDataObject) -> [CmdSubTrack](CmdSubTrackDataObject) -> [CmdEvent](CmdEventDataObject)
