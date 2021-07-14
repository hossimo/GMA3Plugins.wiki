## AddFixtures
### Signature
```lua
AddFixtures( table fixture_definition) : true on success or nil
```
### Parameters:
Name                | Type  | Description                                         | Optional
--                  | --    | --                                                  | --
Fixture Definition  | table | Defines the parameters of the fixture to be patched | 


### Fixture Definition
fixture = {
     "mode"    =         ,-- ??    : handle to DMX mode
    ,"amount"  =         ,-- int   : number of fixtures to patch
    [,"undo"   = ]       ,-- string:
    [,"parent" = ]       ,-- handle:
    [,"insert_index" = ] ,-- int   :
    [,"idtype" =]        ,-- string:
    [,"cid"    =]        ,-- string:
    [,"fid"    =]        ,-- string:
    [,"name"   =]        ,-- string:
    [,"layer"  =]        ,-- string:
    [,"class"  =]        ,-- string:
    [,"patch"  =]         -- array :

}
 
### Returns:
true on success or nil
