## UserVars()
### Parameters:
None
### Returns:
object: UserVars Object

### Examples:
``` ruby
local userVar = UserVars()  --grab the user var object to be used in Set/Get/Delete operations`
local setSuccess = SetVar(userVar, "COUNTER", 42)`
local result = GetVar(userVar, "COUNTER") -- result = 42`
local delSuccess = DelVar(userVar, "COUNTER") `
```