## CurrentUser() : [UserDataObject](UserDataObject)
### Brief:
Returns a data object to the currently logged-in user session.

[Offical Documentation Link](https://help2.malighting.com/Page/grandMA3/lua_currentuser/CurrentUser)

### Parameters:
None

### Returns:
Type | Description
-- | --
[UserDataObject](UserDataObject) | The currently logged in user 

### Examples:
```lua
Echo("Current Users")
Echo("Name: " .. CurrentUser().Name)            -- Admin
Echo("Rights: " .. CurrentUser().Rights)        -- Admin
Echo("Language: " .. CurrentUser()["Language"]) -- en

```