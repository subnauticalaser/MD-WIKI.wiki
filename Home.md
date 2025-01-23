# Script Policies!
As a Replacement for the old '**Identity**' System, we made '**PolicyIdentity**' Instead!

```diff
+ CoreScriptPolicySecurity - Identity Level 3
+ PluginPolicySecurity - Identity Level 1
```


# Services!
To use Service(s) in the Script, you are required to use '**GetService**' in the '**plugin**' Global Variable!

```lua
local PolicyService = plugin:GetService('PolicyService') -- table
local CoreScript = plugin:GetService('CoreScriptService') -- ERROR, CANNOT ACCESS SERVICE!
```


## Services

### PolicyService

Description: Controls the Policy Of the Script runned it! \
Security: ``PluginSecurity`` \
Functions:

#### GetPolicyInfo
Description: Gets the Information about what Information from the Policy runned it!\
Exsample: 
```lua
local Information = PolicyService:GetPolicyInfo() -- Returns: table: Identity: The identity number of what runned it; Name: The name of the Identity that Runned it!
```


### CoreScriptService

Description: Used by CoreScripts too perform tasks needed in the Script! \
Security: ``CoreScriptPolicySecurity`` \
LockedSecurity: ``Yes`` \
Functions:

#### require
Description: Bypasses Module needing to check Identity! \
Exsample:
```lua
local require = CoreScriptService:require(script.System32.System32) -- table
```

#### loadPlugin
Description: Loads a Plugin by just its Path! \
Exsample:
```lua
local loadPlugin = CoreScriptService:loadPlugin('SubnauticaLaser/Plugins/test.lua')
```

#### loadstringAtCoreScript
Description: Runs a Script as a CoreScript! \
Exsample:
```lua
CoreScriptService:loadstringAtCoreScript("local identity, name = CoreScript:GetService('PolicyService'):GetPolicyInfo(); print(identity, name) -- 3 CoreScriptSecurity", script.CoreScripts.CoreUtilites.Ping_Topbar)
```


### ScriptHelperDebuggerService
Description: Helps the CoreScripts, control the envirement of the Plugins, and other CoreScripts. \
Security: ``CoreScriptPolicySecurity`` \
SecurityLocked: ``Yes`` \
Functions:


#### GiveOwnGlobals
Description: Gives the Function its own Globals by just its function and table. \
Exsample:
```lua
ScriptHelperDebuggerService:GiveOwnGlobals(function()
     print('Attempting to read Plugin: ' .. tostring(plugin.Name)) -- Attempting to read Plugin: GG
end, {
    plugin = {Name = 'GG'}
})
```


### TestService

Description: Used to perform Tests like, the UNC Test. \
Security: ``PluginSecurity`` \


#### RunUNCTest

Description: Runs the UNC Test.
Exsample:
```lua
TestService:RunUNCTest()
```


# Tags

``SecurityLocked``: Used to make it so, when Enabled, cannot use Service any other than the Acutal Identity Provided!