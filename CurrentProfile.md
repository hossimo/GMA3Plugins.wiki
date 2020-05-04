## CurrentProfile() : [UserProfile](UserProfile)
### Brief:
Returns the [UserProfile](UserProfile) for the currently logged in user

### Paramiters:
 Name | Type  | Description | Optional
-- | -- | -- | --

### Returns:
Type | Description
-- | --
[UserProfile](UserProfile) | Returns the current users UserProfile

### Examples:
```lua
local result = ""
-- check the status of the Screen Encoder
if CurrentProfile().ScreenEncoder then  -- returns true/false
    result = "On"
else
    result = "Off"
end
Echo("Before Encoder is " .. result)

-- invert the Screen Encoder
CurrentProfile().ScreenEncoder = not CurrentProfile().ScreenEncoder

-- check the status of the Screen Encoder
if CurrentProfile().ScreenEncoder then
    result = "On"
else
    result = "Off"
end
Echo("After Encoder is " .. result)
```