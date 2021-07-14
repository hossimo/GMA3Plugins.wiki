# grandMA3 LUA Functions
*Index updated for 1.5.2.1*

### Please note
The below information is not official and has been tested on a trial and error basis; thus may be missing or incorrect information. Please take care when using any of the below functions. The below index of functions has been updated but linked documents may not have been updated at this point.

### Official Documentation
As of 1.5.2 MA Lighting has started provide information regarding Lua and API functions. You can find further information in the [Help pages](https://help2.malighting.com/Page/grandMA3/lua_functions/en/). Additionally you can now export a list of functions in your current version of software using the [HelpLua](https://help2.malighting.com/Page/grandMA3/lua_function_list/en/) command. the below list is durrived from the HelpLua command on software version 1.5.2.1.

### How can I help?
If you have found and tested some function that has not been added to this list you can create an [Issue](https://github.com/hossimo/GMA3Plugins/issues/new?assignees=&labels=documentation&template=wiki-template.md&title=WIKI+-+TEMPLATE%28%29) with the details.

***

## OBJECT-FREE API
AddFixtures({mode:handle to DMX mode, amount:integer [,undo: string][,parent: handle][,insert_index:integer][,idtype:string][,cid:string][,fid:string][,name:string][,layer:string][,class:string][,patch:{array 1..8: string address}]}): true on success or nil
AddIPAddress(light_userdata: interface handle): nothing
* [AddonVars](AddonVars)
* [BuildDetails](BuildDetails)
* [⚠ CheckDMXCollision](CheckDMXCollision)
* [CheckFIDCollision](CheckFIDCollision)
* [⚠ CloseAllOverlays](CloseAllOverlays)
* [CloseUndo](CloseUndo)
* [Cmd](Cmd)
* CmdIndirect
* CmdIndirectWait
* CmdObj
* ColMeasureDeviceDarkCalibrate
* ColMeasureDeviceDoMeasurement
* [Confirm](Confirm)
CreateNeuralTraining(integer : InputLayerSize, integer: OutputLayerSize, table : TrainingValues, String : filename): 
* [CreateUndo](CreateUndo)
* [CurrentExecPage](CurrentExecPage)
* [CurrentProfile](CurrentProfile)
* CurrentUser
* [DataPool](DataPool)
* [DefaultDisplayPositions](DefaultDisplayPositions)
* [DelVar](DelVar)
* DeleteIPAddress
* [DeskLocked](DeskLocked)
* DirList
* [Echo](Echo)
* [Enums](Enums): table
* [ErrEcho](ErrEcho)
* [ErrPrintf](ErrPrintf)
* Export
* [⚠ ExportCSV](ExportCSV)
* [⚠ ExportJson](ExportJson)
* [FileExists](FileExists)
* FindBestDMXPatchAddr
* FindBestFocus
* FindNextFocus
* FindTexture
* FixtureType
* FromAddr
* [GetAttributeByUIChannel](GetAttributeByUIChannel)
* [GetAttributeCount](GetAttributeCount)
* [GetAttributeIndex](GetAttributeIndex)
* GetButton
* GetChannelFunction
* GetChannelFunctionIndex
* [GetDisplayByIndex](GetDisplayByIndex)
* [GetDisplayCollect](GetDisplayCollect)
* [GetDMXUniverse](GetDMXUniverse)
* [GetDMXValue](GetDMXValue)
* GetExecutor
* GetFailedFrameCounter
* GetFocus
* GetFocusDisplay
* [⚠ GetPath](GetPath)
* [GetPathOverrideFor](GetPathOverrideFor)
* [GetPathSeparator](GetPathSeparator)
* [GetPathType](GetPathType)
* GetPresetData
* GetProgPhaser
* GetProgPhaserValue
* GetPropertyColumnId
* GetRTChannel
* GetRTChannelCount
* GetRTChannels
* GetSelectedAttribute
* [GetSubfixture](GetSubfixture)
* [GetSubfixtureCount](GetSubfixtureCount)
* [GetTokenName](GetTokenName)
* [GetTokenNameByIndex](GetTokenNameByIndex)
* GetTopModal
* GetTopOverlay
* GetUIChannel
* GetUIChannelCount
* GetUIChannelIndex
* GetUIChannels
* GetUIObjectAtPosition
* [GetVar](GetVar)
* [GlobalVars](GlobalVars)
* HandleToInt
* HandleToStr
* HookObjectChange
* [HostOS](HostOS)
* [HostSubType](HostSubType)
* [HostType](HostType)
* Import
* [IncProgress](IncProgress)
* IntToHandle
* IsObjectValid
* Keyboard
* KeyboardObj
* LoadExecConfig
* MasterPool
* [MessageBox](MessageBox)
* Mouse
* MouseObj
* [Obj](Obj): table
* ObjectList
* OverallDeviceCertificate
* [Patch](Patch)
* PluginVars
* [PopupInput](PopupInput)
* [Printf](Printf)
* Programmer
* ProgrammerPart
* Pult
* RefreshLibrary
* ReleaseType
* [Root](Root)
* RTSectionDeltaTime
* SaveExecConfig
* [Selection](Selection)
* SelectionComponentX
* SelectionComponentY
* SelectionComponentZ
* [SelectionCount](SelectionCount)
* [SelectionFirst](SelectionFirst)
* [SelectionNext](SelectionNext)
* SelectionNotifyBegin
* SelectionNotifyEnd
* SelectionNotifyObject
* [SerialNumber](SerialNumber)
* SetBlockInput
* SetColor
* SetLED
* SetProgPhaser
* SetProgPhaserValue
* [SetProgress](SetProgress)
* [SetProgressRange](SetProgressRange)
* [SetProgressText](SetProgressText)
* SetRTTimeAllowance
* [SetVar](SetVar)
* [ShowData](ShowData)
* ShowSettings
* [StartProgress](StartProgress)
* [StopProgress](StopProgress)
* StrToHandle
* [SyncFS](SyncFS)
* [TextInput](TextInput)
* [Time](Time)
* [⚠ Timer](Timer)
* ToAddr
* [Touch](Touch)
* TouchObj
* Unhook
* UnhookMultiple
* [UserVars](UserVars)
* [Version](Version)
* WaitModal
* WaitObjectDelete

## OBJECT_API
* AddListChildren
* AddListChildrenNames
* AddListLuaItem
* AddListLuaItems
* AddListNumericItem
* AddListNumericItems
* AddListObjectItem
* AddListPropertyItem
* AddListPropertyItems
* AddListRecursiveNames
* AddListStringItem
* AddListStringItems
* Addr
* AddrNative
* Append
* Aquire
* Changed
* Children
* ClearList
* ClearUIChildren
* CommandAt
* CommandCall
* CommandCreateDefaults
* CommandDelete
* CommandStore
* Compare
* Copy
* Count
* Create
* CurrentChild
* Delete
* Export
* Find
* FindListItemByName
* FindListItemByValueStr
* FindParent
* FindRecursive
* FindWild
* Get
* GetAssignedObj
* GetChildClass
* GetClass
* GetDisplay
* GetDisplayIndex
* GetExportFileName
* GetFader
* GetFaderText
* GetListItemAppearance
* GetListItemButton
* GetListItemName
* GetListItemsCount
* GetListItemValueI64
* GetListItemValueStr
* GetListSelectedItemIndex
* GetOverlay
* GetScreen
* GetUIChild
* GetUIChildrenCount
* GetUIEditor
* GetUISettings
* GridCellExists
* GridGetBase
* GridGetCellData
* GridGetCellDimensions
* GridGetData
* GridGetDimensions
* GridGetParentRowId
* GridGetScrollCell
* GridGetScrollOffset
* GridGetSelectedCells
* GridGetSelection
* GridGetSettings
* GridIsCellReadOnly
* GridIsCellVisible
* GridScrollCellIntoView
* GridSetColumnSize
* GridsGetExpandHeaderCell
* GridsGetLevelButtonWidth
* HasActivePlayback
* HasEditSettingUI
* HasEditUI
* HasParent
* HookDelete
* Import
* Index
* InputCallFunction
* InputHasFunction
* InputRun
* InputSetAdditionalParameter
* InputSetEditTitle
* InputSetTitle
* Insert
* IsClass
* IsEmpty
* IsListItemEmpty
* IsListItemEnabled
* IsValid
* Load
* MaxCount
* OverlaySetCloseCallback
* Parent
* PropertyCount
* PropertyName
* PropertyType
* Ptr
* Remove
* RemoveListItem
* Resize
* Save
* ScrollDo
* ScrollGetInfo
* ScrollGetItemByOffset
* ScrollGetItemOffset
* ScrollGetItemSize
* ScrollIsNeeded
* SelectListItemByIndex
* SelectListItemByName
* SelectListItemByValue
* Set
* SetChildren
* SetEmptyListItem
* SetEnabledListItem
* SetFader
* SetListItemAppearance
* SetListItemName
* SetListItemValueStr
* SetPositionHint
* ShowModal
* ToAddr
* UIChildren
* UILGGetColumnAbsXLeft
* UILGGetColumnAbsXRight
* UILGGetColumnWidth
* UILGGetRowAbsYBottom
* UILGGetRowAbsYTop
* UILGGetRowHeight
* WaitChildren
* WaitInit


## Referances
* [ActivationGroup](ActivationGroup)
* [Attribute](Attribute)
* [AttributeDefinations](AttributeDefinations)
* [Feature](Feature)
* [FeatureGroup](FeatureGroup)
* [Patch Data Object](PatchDataObject)
* [Root Data Object](RootDataObject)
* [ShowData Data Object](ShowDataDataObject)
* [SubFixture Data Object](SubfixtureDataObject)
* [UserProfile](UserProfile)
* [Text Input Plugins](Text-Input-Plugins)

## LUA specific
* _G
* _VERSION
* __CallbacksRegistry
* assert
* collectgarbage
* [coroutine](coroutine)
* debug
* dofile
* error
* getmetatable
* ~~idx~~ _removed in v1.4.0.2_
* io
* ipairs
* ~~last~~ _removed in v1.4.0.2_
* load
* loadfile
* math
* next
* os
* package
* pairs
* pcall
* print
* rawequal
* rawget
* rawlen
* rawset
* require
* select
* setmetatable
* string
* table
* tonumber
* tostring
* type
* utf8
* xpcall