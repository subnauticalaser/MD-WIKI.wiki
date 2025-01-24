# Script Policies!
As a Replacement for the old '**Identity**' System, we made '**PolicyIdentity**' Instead!

```diff
+ CoreScriptPolicySecurity - Identity Level 3
+ AddonPolicySecurity - Identity Level 2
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
Security: ``PluginSecurity``


#### RunUNCTest

Description: Runs the UNC Test. \
Exsample:
```lua
TestService:RunUNCTest()
```

#### RunVulnerabilityTestV1

Description: Runs the Vulnerability Test - V1 \
Exsample:
```lua
TestService:RunVulnerabilityTestV1()
```

#### RunVulnerabilityTestV2

Description: Runs the Vulnerability Test - V2 \
Exsample:
```lua
TestService:RunVulnerabilityTestV2()
```




### GameService

Security: ``PluginSecurity``


#### GetPiggyService

Description: Returns a table, that has verius functions that can be used to help you, make your script. \
Exsample:
```lua
local PiggyService = GameService:GetPiggyService()
```


##### PiggyService

Functions:

###### GetItemsFolder

Description: Gets the ItemsFolder. Works in book 1 and 2. \
Exsample:
```lua
local ItemsFolder: Folder = PiggyService:GetItemsFolder()
```


###### TranslateItemByInstance

Description: Translate the Item from its Instance Provided. WARNING: Please Report any Errors, or missing Items from this Function in the #issues Section, or in the Official Discord Server. \
Exsample:
```lua
local Red_Keycard_Name: string = PiggyService:TranslateItemByInstance(ItemsFolder:GetChildren()[1])
```


### RobloxUNCCreatorService

Description: Used to create UNC Test Copies! \
Security: ``PluginSecurity``\
Functions:


#### SetName

Description: Set the Name of what is printed like: 'Executor Vun Test'. \
Exsample:
```lua
RobloxUNCCreatorService:SetName('Executor Vun Test')
```


#### ToggleTitle

Description: Toggles whether, 'Roblox UNC Test API - ' should be printed with the Name. \
Default: true \
Exsample:
```lua
RobloxUNCCreatorService:ToggleTitle()
```


#### RegisterOn

Description: Register an event that will be fired, at a point on the Test. \
Members: 
 * **Start** - Fires when the Test Starts!
 * **TestFailed** - [BETA]: Fires when a Test Fails!

Exsample:
```lua
RobloxUNCCreatorService:RegisterOn('Start', function()
     print('GGs, Test Started!')
end)
```


#### AddTestToPos

Description: Adds a Test to the List of Tests that will be Executed. NOTE: use the 2nd parameter to set the Position of the Test, Default Set to the lenght of Tests by Default! \
Exsample:
```lua
RobloxUNCCreatorService:AddTestToPos({
    Name = 'Players:ReportAbuse', -- Required: This Feild is Required for the Test!
    func = function() -- Optional: if no 'function' provided, will print with the 'No-Test' Emoji!
         Players:ReportAbuse()
    end
})
```


#### StartAllTests

Description: Starts all of the Tests in order, you added them in. \
Exsample:
```lua
RobloxUNCCreatorService:StartAllTests()
```



### RobloxPromptService

Description: Used by the Addons and CoreScripts of the Script, to send out a Roblox ErrorPrompt. \
Security: ``AddonSecurity``




# Tags

``SecurityLocked``: Used to make it so, when Enabled, cannot use Service any other than the Acutal Identity Provided!