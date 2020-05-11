## Page Data Object
### Brief:
This object represents a Executor page on the console.

_This may not be an extensive list of properties._

The property name can be refered as follows:
`Function(x).Name`
- `Function(x)["Name"]`

If the property name starts with a digit, contains a space or is a reserved word you must use the ["Property"] syntax. See [Section 2.1 of the Lua manual for more information](https://www.lua.org/manual/5.1/manual.html#2.1)

### Properties:
 Name | Type  | Description
  -- | -- | -- 
:Parent()       | [Pages](PagesDataObject)  |
:GetClass()     | string | "Page" 
:Children()     | table | Returns a table of Exec(ExecDataObject) attched to this page
Lock | string | lock state
No | number | Pool index for the selected page
Index | function | Belive this returns a function that when called returns the same number as the above 'No' Property
Name | string | Name of the current page
Scribble | [Scribble](ScribbleDataObject) | returns the scribble data object attached to this page
Appearance | [Appearance](AppearanceDataObject) | returns the Appearance data object attached to this page