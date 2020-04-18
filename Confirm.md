<!----- Confirm ----->
<a name="Confirm"></a>

## Confirm([string:Header [, string:Body]) : boolean
### Breif:
Displays the user a OK/Cancel question with header and multiline body text

### Paramiters:
 Name | Description | Optional
-- | -- | --
 string:Header | Header text | ✔
 object:Body | Multiline body text | ✔

### Returns:
boolean: OK
false: Cancel

### Examples:
```lua
local result = Confirm("Do you want to exit?", "Are you sure?")
```
<!----- Confirm ----->
