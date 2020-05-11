## Exec Data Object
### Brief:
This object represents a Executor.

_This may not be an extensive list of properties._

The property name can be refered as follows:
`Function(x).Name`
- `Function(x)["Name"]`

If the property name starts with a digit, contains a space or is a reserved word you must use the ["Property"] syntax. See [Section 2.1 of the Lua manual for more information](https://www.lua.org/manual/5.1/manual.html#2.1)

### Properties:
 Name | Type  | Description
  -- | -- | -- 
:Parent()       | [Page](PageDataObject) |
:GetClass()     | string | "Exec" 
:Children()     | table | Zero Length Table
Lock | string | lock state
No | number | Executor Number (1xx, 2xx, 3xx, 4xx)
Index | function | returns same as 'No'
Name | string | Full name of the Executor "Exec <Index> : <SequenceName>"
Key | string | The Executor button type. e.g. "Go+"
Fader | string | The Fader type. e.g. "Master"
Encoder | string | The Encoder type. e.g. "Master"
EncoderLeft | string | The Encoder Left Action. e.g. "<<<"
EncoderRight | string | The Encoder Right Action. e.g. "<<<"
KeyCmd | string |
EncoderClickCMD | string |
EncoderRightCMD | string |
EncoderLeftCMD | string |
MAKey | string |
MAFader | string |
MAEncoder | string |
MAEncoderLeft | string |
MAEncoderRight | string |
MAKeyCmd | string |
MAEncoderClickCMD | string |
MAEncoderRightCMD | string |
MAEncoderLeftCMD | string |
PrimanyAssignmentChanged | number \| nil |
SecondaryAssignmentChanged | number \| nil |
Width | number | width of the Encoder
Height | number | Height of the encoder
Object | Data Object | Returns the type of object assigned to this execuitor. E.g. [Sequence](SequenceDataObject), [World](WorldDataObject), [MasterGrand](MasterGrandDataObject)
Config | [Configuration](ConfigurationDataObject) |
TotalPrimanyAssignmentChanged | number \| nil |
TotalSecondaryAssignmentChanged | number \| nil |