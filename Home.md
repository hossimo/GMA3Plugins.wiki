# grandMA3 LUA Functions
*Index updated for 2.0.0.4*

### Please note
The below information is not official and has been tested on a trial-and-error basis; thus may be missing or incorrect information. Please take care when using any of the below functions. The below index of functions has been updated but linked documents may not have been updated at this point.

### Official Documentation
As of 1.5.2 MA Lighting has started providing information regarding Lua and API functions. You can find further information in the [Help pages](https://help2.malighting.com/Page/grandMA3/lua_object/en/lua). Additionally, you can now export a list of functions in your current version of the software using the [HelpLua](https://help2.malighting.com/Page/grandMA3/keyword_helplua/en/helplua) command. the below list is derived from the HelpLua command on software version 1.5.2.1.

### How can I help?
If you have found and tested some function that has not been added to this list you can create an [Issue](https://github.com/hossimo/GMA3Plugins/issues/new?assignees=&labels=documentation&template=wiki-template.md&title=WIKI+-+TEMPLATE%28%29) with the details.

***

## New in v2.0 but not listed in [HelpLua](https://help.malighting.com/grandMA3/2.0/HTML/keyword_helplua.html).
* GridsGetExpandedHeaderCellState()
* ReleaseProfiling()

## OBJECT-FREE API
* [AddFixtures](AddFixtures)
* ~~AddIPAddress (v2.0)~~
* [AddonVars](AddonVars)
* [BuildDetails](BuildDetails)
* [⚠ CheckDMXCollision](CheckDMXCollision)
* [CheckFIDCollision](CheckFIDCollision)
* ClassExists (v2.0)
* [⚠ CloseAllOverlays](CloseAllOverlays)
* [CloseUndo](CloseUndo)
* [Cmd](Cmd)
* CmdIndirect
* CmdIndirectWait
* CmdObj
* ColMeasureDeviceDarkCalibrate
* ColMeasureDeviceDoMeasurement
* ConfigTable (v2.0)
* [Confirm](Confirm)
* CreateDirectoryRecursive (v2.0)
* ~~CreateNeuralTraining (v2.0)~~
* CreateMultiPatch (v2.0)
* [CreateUndo](CreateUndo)
* CurrentEnvironment (v2.0)
* [CurrentExecPage](CurrentExecPage)
* [CurrentProfile](CurrentProfile)
* CurrentScreenConfig (v2.0)
* [CurrentUser](CurrentUser)
* [DataPool](DataPool)
* [DefaultDisplayPositions](DefaultDisplayPositions)
* [DelVar](DelVar)
* ~~DeleteIPAddress (v2.0)~~
* [DeskLocked](DeskLocked)
* DeviceConfiguration (v2.0)
* DevMode3d (v2.0)
* DirList
* DrawPointer (v2.0)
* DumpAllHooks (v2.0)
* [Echo](Echo)
* ~~[Enums](Enums): table (v2.0)~~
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
* FirstDmxModeFixture (v2.0)
* FixtureType
* FromAddr
* GetApiDescriptor (v2.0)
* [GetAttributeByUIChannel](GetAttributeByUIChannel)
* [GetAttributeCount](GetAttributeCount)
* [GetAttributeIndex](GetAttributeIndex)
* GetButton
* GetChannelFunction
* GetChannelFunctionIndex
* GetClassDerivationLevel (v2.0)
* GetCurrentCue (v2.0)
* GetDebugFPS (v2.0)
* [GetDisplayByIndex](GetDisplayByIndex)
* [GetDisplayCollect](GetDisplayCollect)
* [GetDMXUniverse](GetDMXUniverse)
* [GetDMXValue](GetDMXValue)
* GetExecutor
* ~~GetFailedFrameCounter (v2.0)~~
* GetFocus
* GetFocusDisplay
* GetObjApiDescriptor (v2.0)
* [⚠ GetPath](GetPath)
* [GetPathOverrideFor](GetPathOverrideFor)
* [GetPathSeparator](GetPathSeparator)
* [GetPathType](GetPathType)
* GetPresetData
* GetProgPhaser
* GetProgPhaserValue
* GetPropertyColumnId
* GetRemoteVideoInfo (v2.0)
* GetRTChannel
* GetRTChannelCount
* GetRTChannels
* GetSample
* GetScreenContent (v2.0)
* GetSelectedAttribute
* GetShowFileStatus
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
* IsClassDerivedFrom (v2.0)
* IsObjectValid
* Keyboard
* KeyboardObj
* LoadExecConfig
* MasterPool
* [MessageBox](MessageBox)
* Mouse
* MouseObj
* ~[Obj](Obj): table~
* [NeedShowSave (v2.0)](NeedShowSave)
* NextDmxModeFixture (v2.0)
* [ObjectList](ObjectList)
* OverallDeviceCertificate
* [Patch](Patch)
* PluginVars
* [PopupInput](PopupInput)
* PrepareWaitObjectChange (v2.0)
* [Printf](Printf)
* Programmer
* ProgrammerPart
* Pult
* RefreshLibrary
* ReleaseType
* RemoteCommand (v2.0)
* [Root](Root)
* ~~RTSectionDeltaTime~~
* SaveExecConfig
* SelectedFeature (v2.0)
* SelectedLayout (v2.0)
* SelectedSequence
* SelectedTimecode (v2.0)
* SelectedTimer (v2.0)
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
* [SetProgPhaser](SetProgPhaser)
* SetProgPhaserValue
* [SetProgress](SetProgress)
* [SetProgressRange](SetProgressRange)
* [SetProgressText](SetProgressText)
* ~~SetRTTimeAllowance~~
* [SetVar](SetVar)
* [ShowData](ShowData)
* ShowSettings
* [StartProgress](StartProgress)
* [StopProgress](StopProgress)
* StrToHandle
* [SyncFS](SyncFS)
* TestPlaybackOutput (v2.0)
* TestPlaybackOutputSteps (v2.0)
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
* CmdlineChildren (v2.0)
* CmdlinePtr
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
* Dump (v2.0)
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
* GetDependencies (v2.0)
* GetDisplay
* GetDisplayIndex
* GetExportFileName
* GetFader
* GetFaderText
* GetLineAt (v2.0)
* GetLineCount (v2.0)
* GetListItemAppearance
* GetListItemButton
* GetListItemName
* GetListItemsCount
* GetListItemValueI64
* GetListItemValueStr
* GetListSelectedItemIndex
* GetOverlay
* GetReferences (v2.0)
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
* GridMoveSelection (v2.0)
* GridScrollCellIntoView
* GridSetColumnSize
* GridsGetColumnById (v2.0)
* GridsGetExpandHeaderCell
* GridsGetExpandHeaderCellState (v2.0)
* GridsGetLevelButtonWidth
* GridsGetRowById (v2.0)
* HasActivePlayback
* HasDependencies (v2.0)
* HasEditSettingUI
* HasEditUI
* HasParent
* HasReferences (v2.0)
* HookDelete
* Import
* Index
* InputCallFunction
* InputHasFunction
* InputRun
* InputSetAdditionalParameter
* InputSetEditTitle
* InputSetMaxLength (v2.0)
* InputSetTitle
* InputSetValue (v2.0)
* Insert
* IsClass
* IsEmpty
* IsEnabled (v2.0)
* IsListItemEmpty
* IsLocked (v2.0)
* IsListItemEnabled
* IsValid
* IsVisible (v2.0)
* Load
* MaxCount
* OverlaySetCloseCallback
* Parent
* PrepareAccess (v2.0)
* PropertyCount
* PropertyInfo (v2.0)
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
* ~~SetEmptyListItem~~
* SetChildrenRecursive (v2.0)
* SetContextSensHelpLink (v2.0)
* SetEmptyListItem (v2.0)
* SetEnabledListItem (v2.0)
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


## References
* [ActivationGroup](ActivationGroup)
* [Attribute](Attribute)
* [AttributeDefinations](AttributeDefinations)
* [Feature](Feature)
* [FeatureGroup](FeatureGroup)
* [Patch Data Object](PatchDataObject)
* [Root Data Object](RootDataObject)
* [ShowData Data Object](ShowDataDataObject)
* [SubFixture Data Object](SubfixtureDataObject)
* [Textures](Textures)
* [Text Input Plugins](Text-Input-Plugins)
* [UserProfile](UserProfile)
* [UserDataObject](UserDataObject)
* [UI Types](UI-Types)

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