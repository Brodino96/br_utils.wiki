# Documentation

## Client [events]

***

### onPedChange `"br_utils:onPedChange"`
* Gets triggered whenever the `PlayerPedId()` of the current client is changed  
* Usage example:
```lua
local function removeCriticalHits()
    SetPedSuffersCriticalHits(PlayerPedId(), (not Config.disableHeadshot))
end

RegisterNetEvent("br_utils:onPedChange")
AddEventHandler("br_utils:onPedChange", removeCriticalHits)
```
This is a snippet from `criticalHits.lua`, by default every ped can suffer critical hits so we have to trigger the function everytime it gets changed
***