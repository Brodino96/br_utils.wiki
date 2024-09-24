# onPedChange
With this I can disable the headshot on players even if they change ped (using scripts like `vMenu`)
```lua
local function removeCriticalHits()
    SetPedSuffersCriticalHits(PlayerPedId(), (not Config.disableHeadshot))
end

RegisterNetEvent("br_utils:onPedChange")
AddEventHandler("br_utils:onPedChange", removeCriticalHits)
```