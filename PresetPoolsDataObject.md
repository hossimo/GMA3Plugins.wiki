## PresetPools Collection Data Object
### Brief:
This object represents the PresetPools collections in the current user profile. This includes pool items line `Dimmer`, ,`Position`, `All 1`, ...

_This may not be an extensive list of properties._

The property name can be refered as follows:
`Function(x).Name`
- `Function(x)["Name"]`

If the property name starts with a digit, contains a space or is a reserved word you must use the ["Property"] syntax. See [Section 2.1 of the Lua manual for more information](https://www.lua.org/manual/5.1/manual.html#2.1)

### Properties:
 Name | Type  | Description
  -- | -- | -- 
:Parent()       | [Pools](PoolsDataObject)  |
:GetClass()     | string | "PresetPools"
:Children()     | table | Returns a table of [Presets](PresetsDataObject) Data Objects. These represent Preset Pool Types and are listed below in (Children)[#Children]
Lock | string | lock state
No | number | Data Pool Index Number
Name | string | Name of the DataPool

### Children:

* 1 - [Dimmer](PresetsDataObject)
* 2 - [Position](PresetsDataObject)
* 3 - [Gobo](PresetsDataObject)
* 4 - [Color](PresetsDataObject)
* 5 - [Beam](PresetsDataObject)
* 6 - [Focus](PresetsDataObject)
* 7 - [Control](PresetsDataObject)
* 8 - [Shapers](PresetsDataObject)
* 9 - [Video](PresetsDataObject)
* 21 - [All 1](PresetsDataObject)
* 22 - [All 2](PresetsDataObject)
* 23 - [All 3](PresetsDataObject)
* 24 - [All 4](PresetsDataObject)
* 25 - [All 5](PresetsDataObject)
